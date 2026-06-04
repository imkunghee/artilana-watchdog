# ARTIORA × TrustMark 실전 연동 가이드

작품 픽셀에 작가 서명을 새기는 02 서명 레이어를 TrustMark로 구현하는 실전 문서.
모든 코드는 [Adobe TrustMark 공식 구현](https://github.com/adobe/trustmark) 기준이며 MIT 라이선스로 상업 이용 가능하다.

---

## 0. TrustMark가 아티오라에 맞는 이유

- 픽셀 전체에 분산 삽입 → JPEG·스크린샷·인쇄를 견딤 ([TrustMark FAQ](https://opensource.contentauthenticity.org/docs/trustmark/faq/))
- 임의 해상도 지원(150px ~ 12K px 이상), RGB·포맷 무관
- C2PA 공식 soft-binding 알고리즘 목록 등재 → 03 증명 레이어(C2PA)와 공식 연결 ([ICCV 2025](https://openaccess.thecvf.com/content/ICCV2025/papers/Bui_TrustMark_Robust_Watermarking_and_Watermark_Removal_for_Arbitrary_Resolution_Images_ICCV_2025_paper.pdf))
- 100비트 페이로드 + BCH 오류정정 → 약 70비트의 안정적 식별자 공간

---

## 1. 설치

```bash
# CPU 환경 (기본)
pip install trustmark

# GPU 환경 (대량 처리 시 권장)
conda create --name trustmark python=3.10
conda activate trustmark
conda install pytorch cudatoolkit=12.8 -c pytorch -c conda-forge
pip install torch==2.1.2 torchvision==0.16.2 -f https://download.pytorch.org/whl/torch_stable.html
pip install trustmark
```

Python 3.8.5 이상 필요 ([설치 문서](https://opensource.contentauthenticity.org/docs/trustmark/)).

---

## 2. 가장 기본: 삽입 → 검증 → 제거

```python
from trustmark import TrustMark
from PIL import Image

# 모델 변형: 'Q'(균형), 'P'(고화질 저노이즈), 'B'(기본), 'C'
tm = TrustMark(verbose=True, model_type='Q')

# (1) 삽입 — 작품에 비가시 서명 새기기
cover = Image.open('artwork.png').convert('RGB')
tm.encode(cover, 'mysecret').save('artwork_signed.png')

# (2) 검증 — 서명 읽기
img = Image.open('artwork_signed.png').convert('RGB')
secret, present, schema = tm.decode(img)
if present:
    print('서명 확인:', secret)
else:
    print('서명 없음 (미등록 or 손상)')

# (3) 제거 — 재서명 전 기존 워터마크 제거
recovered = tm.remove_watermark(img)
recovered.save('artwork_clean.png')
```

핵심 포인트: **삽입 결과는 반드시 PNG 등 무손실로 저장**한다. 삽입 직후 JPEG로 저장하면 자기 자신의 압축으로 손상될 수 있다. 배포용 JPEG 변환은 그 다음 단계에서 별도로 한다.

---

## 3. 아티오라 페이로드 설계 — 무엇을 새길 것인가

100비트는 작다. 작가 정보 전체를 넣지 말고 **짧은 ID만 새기고, 나머지는 DB에서 조회**하는 구조로 간다. (TrustMark 자체가 contentcredentials.org 방식의 짧은 ID 권장)

```
픽셀에 새기는 것:  artiora:000123ab   (작품 등록 ID, 짧게)
DB에서 조회하는 것: 작가 DID, 등록 해시, 등록 시각, C2PA manifest URL ...
```

이렇게 하면 픽셀 워터마크가 03 C2PA 메타데이터로 가는 "포인터" 역할을 한다 — 메타데이터가 벗겨져도 픽셀 ID로 원본 레코드를 복원할 수 있다.

---

## 4. 아티오라 등록 파이프라인 (실전 함수)

작가가 작품을 등록하는 순간 실행되는 흐름. 등록 ID 생성 → DB 기록 → 워터마크 삽입 → 무손실 원본 + 배포용 JPEG 동시 생성.

```python
import hashlib, secrets, datetime
from PIL import Image
from trustmark import TrustMark

tm = TrustMark(verbose=False, model_type='Q')

def register_artwork(image_path, artist_did, db):
    """작품 등록 + 워터마크 삽입. db는 임의의 저장소 핸들."""
    img = Image.open(image_path).convert('RGB')

    # 1) 짧은 작품 ID 발급 (픽셀에 새길 식별자)
    work_id = 'artiora:' + secrets.token_hex(4)   # 예: artiora:9f3a1c02

    # 2) 등록 해시 (원본 무결성 증명용 — DB에만 보관)
    reg_hash = hashlib.sha256(img.tobytes()).hexdigest()

    # 3) DB에 풀 레코드 저장 (픽셀엔 안 들어가는 정보)
    db.save({
        'work_id': work_id,
        'artist_did': artist_did,          # did:web 기반 작가 신원 (01 레이어)
        'reg_hash': reg_hash,
        'registered_at': datetime.datetime.utcnow().isoformat(),
        'c2pa_manifest': None,             # 03 레이어에서 채움
    })

    # 4) 픽셀에 워터마크 삽입 → 무손실 원본 저장
    signed = tm.encode(img, work_id)
    signed.save(f'{work_id.replace(":", "_")}_master.png')   # 마스터(무손실)

    # 5) 배포용 JPEG 생성 (워터마크는 삽입 후이므로 유지됨)
    signed.save(f'{work_id.replace(":", "_")}_web.jpg', quality=92)

    return work_id, reg_hash
```

마스터(PNG)는 작가 보관용·증명용, web.jpg는 아트스테이션 등 외부 쇼윈도 배포용이다.

---

## 5. 검증 파이프라인 — 도용 의심 이미지 추적

누군가 퍼간 이미지(스크린샷·재압축본 포함)에서 원작자를 역추적하는 함수.

```python
def verify_artwork(suspect_path, db):
    """의심 이미지에서 워터마크를 읽어 원작 레코드 조회."""
    img = Image.open(suspect_path).convert('RGB')
    secret, present, schema = tm.decode(img)

    if not present:
        return {'status': 'no_watermark',
                'msg': '서명 미검출 — 강한 재생성 공격을 받았거나 미등록 작품'}

    record = db.lookup(secret)   # 픽셀에서 읽은 work_id로 DB 조회
    if record is None:
        return {'status': 'unknown_id', 'work_id': secret}

    return {
        'status': 'verified',
        'work_id': secret,
        'artist_did': record['artist_did'],
        'registered_at': record['registered_at'],
        'c2pa_manifest': record['c2pa_manifest'],
    }
```

`present`가 False여도 곧장 "도용 아님"이 아니다 — diffusion 재생성 등 강한 공격일 수 있으니 "검출 실패"로만 표기한다. (정직한 한계 원칙)

---

## 6. 3단 레이어 통합 — TrustMark를 C2PA와 잇기

TrustMark는 C2PA의 soft-binding 목록에 있으므로, 워크플로우는 이렇게 묶인다:

```
[01 신원]  작가 로그인 → did:web 작가 DID 확보
              │
[02 서명]  register_artwork() → 픽셀에 work_id 삽입 (TrustMark)
              │
[03 증명]  C2PA manifest 생성 → work_id를 soft-binding으로 연결
              → manifest URL을 DB record['c2pa_manifest']에 저장
```

C2PA manifest 생성은 [c2patool](https://github.com/contentauth/c2patool) 또는 [c2pa-python](https://github.com/contentauth/c2pa-python)으로 처리한다. 핵심은 **픽셀 워터마크의 work_id와 C2PA manifest를 같은 키로 묶는 것** — 이러면 메타데이터가 업로드 중 벗겨져도 픽셀에서 work_id를 읽어 manifest를 복원한다.

---

## 7. 운영 시 주의사항 (체크리스트)

- [ ] **무손실 저장 먼저, JPEG 변환은 그 다음.** encode 직후 JPEG 저장 금지.
- [ ] **재서명 시 기존 워터마크 제거.** `remove_watermark()`를 먼저 돌리지 않고 여러 번 덧씌우면 화질 열화 ([FAQ](https://opensource.contentauthenticity.org/docs/trustmark/faq/)).
- [ ] **강도(WM_STRENGTH) 조절.** 인쇄·실물 굿즈용은 강도를 1.0→1.5로 올리면 종이·토트백까지 견딤.
- [ ] **모델 변형 선택.** 일반 웹 배포는 'Q', 화질이 최우선인 고해상도 원화는 'P'.
- [ ] **150px 이상 유지.** 너무 작은 썸네일에서는 검출률 하락.
- [ ] **대량 처리는 GPU.** 작품 수천 점 일괄 등록 시 CPU는 느림.

---

## 8. 한 줄 결론

> 순수 LSB는 JPEG 한 번에 죽지만, TrustMark는 픽셀 전체에 분산 삽입돼 일상적 가공을 견디고 C2PA와 공식 연결된다.
> 단, diffusion 재생성엔 어떤 워터마크도 취약하므로 "지울 수 없다"가 아니라 "출처 추적성 유지·도용 비용 상승"으로 포지셔닝한다.

---

### 출처
- TrustMark 공식 구현·문서: [github.com/adobe/trustmark](https://github.com/adobe/trustmark), [CAI 문서](https://opensource.contentauthenticity.org/docs/trustmark/)
- 강건성·운영 파라미터: [TrustMark FAQ](https://opensource.contentauthenticity.org/docs/trustmark/faq/)
- 논문: [TrustMark, ICCV 2025](https://openaccess.thecvf.com/content/ICCV2025/papers/Bui_TrustMark_Robust_Watermarking_and_Watermark_Removal_for_Arbitrary_Resolution_Images_ICCV_2025_paper.pdf)
- 재생성 공격 한계: [NeurIPS 2024](https://neurips.cc/virtual/2024/poster/96428)
- C2PA 연동 도구: [c2patool](https://github.com/contentauth/c2patool), [c2pa-python](https://github.com/contentauth/c2pa-python)

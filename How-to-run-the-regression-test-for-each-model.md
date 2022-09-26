# Terminology

이 repository 하에서 regression test란 NPU 장치를 요구하는 테스트를 의미합니다.

# Overview for the test directory structure

현재 tests 디렉토리의 구조는 다음과 같습니다.
```
tests/    
└─ unit/
│   └─ test_some_unit_tests.py
│       ...
└─ accuracy/
    └─ test_some_npu_tests.py
```
- `unit/` directory는 소단위의 유닛 테스트들을 포함하고 있으며, NPU 장치 없이 동작합니다.
- `accuracy/` directory는 모델 별 정확도 테스트를 포함하고 있으며, NPU 장치를 요구하는 테스트입니다.

# How to trigger regression tests in a Pull Request

풀 리퀘스트 내에서 다음과 같이 regression test를 수행할 수 있습니다.

- `tekton/regression-model-***` 라벨을 붙이면 *** 모델에 대한 regression test를 수행합니다.
  - 예시) `tekton/regression-model-ssd-resnet34` 라벨을 붙이면 ssd-resnet34 모델에 대한 regression test를 수행합니다.
  - 주의) `tekton/` 라벨은 해당 PR이 Regression test를 다루고 있음을 표시하기 위함이 아닙니다.
    - 라벨을 붙이는 순간 K8s를 통해 NPU를 비롯한 리소스가 할당되고 테스트를 수행하니 주의해주세요.
  - **주의) underscore(_)가 아닌 hyphen(-)를 사용함을 유의해주세요.**

- 현재 각 모델별 regression test 수행시간은 대략 다음과 같습니다.
  - TBU

# Toolchain versions

모든 Regression test는 현재(2022-09-24) 기준, `TOOLCHAIN_VERSION=0.8.0-2+nightly-220918` 버전으로 검증합니다.

- `220827` 버전에서 ssd-large 모델이 높은 빈도로 hang 현상을 보였습니다. 개발이 진행중인 nightly 버전은 unstable하게 동작할 수 있습니다.

# How to add a regression test for a new model

(1) 해당 모델을 검증하는 테스트를 작성합니다.
  - accuracy를 검증하는 테스트라면 `accuracy/` 하위에 작성해 주세요.
  - 테스트 디렉토리는 의미에 따라 구분합니다.

(2) 해당 테스트를 올바르게 트리거하는 script를 Makefile에 작성합니다.
- CI에 의해 트리거되려면 Makefile target의 이름이 반드시 다음의 naming 규칙을 따라야 합니다.
  - regression-test-*** (***: model 이름)
  - 예시) `regression-test-resnet50`, `regression-test-ssd-resnet34`
  - **주의) underscore(_)가 아닌 hyphen(-)를 사용함을 유의해주세요.**
    - Tekton Triggerbinding의 CEL expression이 underscore를 사용하면 의도대로 동작하지 않습니다.


(3) 앞에서 기술된 내용과 같이, PR 내 label을 사용하여 CI를 트리거합니다.

# How to add the dataset required for the regression test

- 데이터셋을 위한 PVC가 next-gen-infra 클러스터의 ci-furiosa-models 네임스페이스 내에 존재합니다.
  - `furiosa-models-dataset`
  - 하위 디렉토리 구조는 현재 다음과 같습니다.
```
/    
└─ coco/
│   └─ annotations
│   │   └─ instances_val2017.json
│   └─ val2017
│       └─ 000000000139.jpg
│       └─ 000000000285.jpg
│       └─ ...
└─ imagenet/
│   └─ aux
│   │   └─ val.txt
│   └─ val
│       └─ ILSVRC2012_val_00000001.JPEG
│       └─ ILSVRC2012_val_00000002.JPEG
│       └─ ...
└─ bdd100k_val/
    └─ val.txt
    └─ labels/100k/val/
    │   └─ ba01e424-d3effc2d.txt
    │   └─ ...
    └─ images/100k/val/
        └─ ba01e424-d3effc2d.jpg
        └─ ...
```


- CI는 동작시 `tests/data/` 에 위 PVC에 대한 symbolic link를 생성하고 있습니다.
- 그래서 PVC `furiosa-models-dataset` 내에 원하는 데이터셋을 추가한 후, Makefile 내에서 `tests/data/` 하위에 데이터가 존재한다고 가정하고 script를 작성하면 CI가 인식합니다.
- 데이터셋을 추가하는 방식은 자유이지만, 통일성을 위해 PVC `furiosa-models-dataset`에 데이터셋을 추가하는 것을 권장합니다.

- **DVC를 통해 데이터셋을 추가하는 것을 권장하지 않습니다.**
  - 데이터셋의 경우 파일의 수가 많아 (imagenet의 경우 50k+) cache 활용 여부와 상관없이 md5 checksum 검증의 오버헤드가 큽니다.
  - imagenet의 경우 dvc pull에 40분 이상의 시간이 소요됩니다.
# Warning
This wiki is no longer maintained
Please refer [official documentation](https://furiosa-ai.github.io/furiosa-models) instead.
***


---

Welcome to the furiosa-models wiki!

## Building
### Prerequisites
```
git clone https://github.com/furiosa-ai/furiosa-models
dvc pull -r s3origin # Set up AWS S3 credential before running it

export DPKG_VERSION=0.8.0-2
sudo apt-get install furiosa-libcompiler=${DPKG_VERSION} \
furiosa-libnux=${DPKG_VERSION} \
furiosa-libnux-extrinsic=${DPKG_VERSION}
```

*Version history*
* 0.8.0-?+nightly-221023

### Building for Development
```
pip install --editable .
```

### Building Documents

#### Build documents directly

```
pip install -r ./docs/requirements.txt
mkdocs build
```

Then, open `site/index.html` under the source root in your web browser.

#### Build and serve using `mkdocs`

```
pip install -r ./docs/requirements.txt
mkdocs serve
# Open 0.0.0.0:8000 in web browser
```

## Testing
```
git clone https://github.com/furiosa-ai/furiosa-models-experimental
cd furiosa-models-experimental
pip install .[test]  # pip install --editable .[test]
pytest ./tests
# or if you have FuriosaAI hardware
pytest ./scripts
# for all tests
pytest .
```

## Updating CI docker image
The docker tag should be same as the toolchain version. 

For example, if the toolchain version is 0.8.0-2+nightly-221023, the tag should be `asia-northeast3-docker.pkg.dev/next-gen-infra/furiosa-ai/furiosa-models:nightly-221023`.
```
DOCKER_TAG=nightly-<NIGHTLY_DATE> make docker-build docker-push
```

For release version, you should use the release version. For example, for 0.8.0 release, the tag should be `asia-northeast3-docker.pkg.dev/next-gen-infra/furiosa-ai/furiosa-models:v0.8.0`.
```
DOCKER_TAG=v<RELEASE_VERSION> make docker-build docker-push
```

## Packaging Binary Wheels
* Follow https://github.com/furiosa-ai/furiosa-models/wiki#prerequisites to install prerequisites.
* Setup .gitconfig and make sure the file contains the credential helper config as following
```
[credential]
    helper = store
```

* `git clone https://github.com/furiosa-ai/furiosa-models`
* Make sure if `$HOME/.git-credentials` exists.
* `make build-wheel`

## Model Sources
| Model       | Contact | Current File | Original Filename | Date     | MD5 Hash (8 chars) | Description                    | Link      |
| ----------- | --------| ------------ | ----------------- |----------| ------------------ | ------------------------------ |-----------|
| ResNet50    | JeongLae Cho | mlcommons_resnet50_v1.5_int8_truncated.onnx | mlcommons_resnet50_v1.5_int8_truncated.onnx | 22-07-20 | 68759383 | Truncated like mlcommons models| [Slack](https://furiosa-ai.slack.com/archives/C03M6M0DT4Z/p1658374521205629) |
| YOLOv5l | [Kevin](kevin.galim@furiosa.ai)   | yolov5l_int8.onnx | yolov5l_warboy_bdd100k_640/weights_i8.onnx [gdrive](https://drive.google.com/file/d/1ss62b0eiWp2ZWo1muKiyMYm68GNITQYr/view?usp=sharing) | 22-09-20 | 0776f5de | YOLOv5 Large. minmax calibration및 _warboy_에 맞도록 upsample대신에 convtranspose를 사용 | [Github](https://github.com/furiosa-ai/kevin-model-zoo), [Slack](https://furiosa-ai.slack.com/archives/C03M6M0DT4Z/p1659547467491099) |
| YOLOv5m | [Kevin](kevin.galim@furiosa.ai)   | yolov5m_int8.onnx | yolov5m_warboy_bdd100k_640/weights_i8.onnx [gdrive](https://drive.google.com/file/d/1ss62b0eiWp2ZWo1muKiyMYm68GNITQYr/view?usp=sharing) | 22-09-20 | ec7aee78 | YOLOv5 Medium. minmax calibration및 _warboy_에 맞도록 upsample대신에 convtranspose를 사용 | [Github](https://github.com/furiosa-ai/kevin-model-zoo), [Slack](https://furiosa-ai.slack.com/archives/C03M6M0DT4Z/p1659547467491099) |

### How to get md5 hash
```
$ md5sum <file>.onnx
68759383c432c580fbfdf0bafe310611
```

## See Also
* [Warboy Target Models](https://www.notion.so/furiosa/Warboy-Target-Models-548fc60cb85d49be8c6f384acbc99815)
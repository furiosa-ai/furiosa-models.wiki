Welcome to the furiosa-models-experimental wiki!

## Building
### Prerequisites
```
git clone https://github.com/furiosa-ai/furiosa-models
git submodule update --init --recursive
dvc pull -r origin # Set up AWS S3 credential before running it

export DPKG_VERSION=0.8.0-2+nightly-220827
sudo apt-get install furiosa-libcompiler=${DPKG_VERSION} \
furiosa-libnux=${DPKG_VERSION} \
furiosa-libnux-extrinsic=${DPKG_VERSION}
```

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

## Model Sources
| Model       | Contact | Current File | Original Filename | Date     | MD5 Hash (8 chars) | Description                    | Link      |
| ----------- | --------| ------------ | ----------------- |----------| ------------------ | ------------------------------ |-----------|
| ResNet50    | JeongLae Cho | mlcommons_resnet50_v1.5_int8_truncated.onnx | mlcommons_resnet50_v1.5_int8_truncated.onnx | 22-07-20 | 68759383 | Truncated like mlcommons models| [Slack](https://furiosa-ai.slack.com/archives/C03M6M0DT4Z/p1658374521205629) |

### How to get md5 hash
```
$ md5sum <file>.onnx
68759383c432c580fbfdf0bafe310611
```

## See Also
* [Warboy Target Models](https://www.notion.so/furiosa/Warboy-Target-Models-548fc60cb85d49be8c6f384acbc99815)
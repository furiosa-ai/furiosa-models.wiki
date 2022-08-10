Welcome to the furiosa-models-experimental wiki!

## Building
### Building for Development
```
git clone https://github.com/furiosa-ai/furiosa-models-experimental
git submodule update --init --recursive
maturine develop
```

### Building Documents
```
pip install mkdocs-material
mkdocs build
```

Then, open `site/index.html` under the source root in your web browser.

## Testing
```
git clone https://github.com/furiosa-ai/furiosa-models-experimental

pip install .[test]
pytest ./scripts
# or
pytest ./tests
# for all tests
pytest .
```

## Model Sources
| Model       | Contact | File name                                   | Date     | MD5 Hash                         | Description                    | Link      |
| ----------- | ----------| ------------------------------------------- |----------| -------------------------------- | ------------------------------ |-----------|
| ResNet50    | JeongLae Cho | mlcommons_resnet50_v1.5_int8_truncated.onnx | 22-07-20 | 68759383c432c580fbfdf0bafe310611 | Truncated like mlcommons models| [Slack](https://furiosa-ai.slack.com/archives/C03M6M0DT4Z/p1658374521205629) |

### How to get md5 hash
```
$ md5sum <file>.onnx
68759383c432c580fbfdf0bafe310611
```

## See Also
* [Warboy Target Models](https://www.notion.so/furiosa/Warboy-Target-Models-548fc60cb85d49be8c6f384acbc99815)
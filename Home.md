Welcome to the furiosa-models-experimental wiki!

## Building
### Building for Development
```
git clone https://github.com/furiosa-ai/furiosa-models-experimental
git submodules update --init --recursive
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
| Model       | MD5 Hash | Description | Link |
| ----------- | -------- |------------ | ---- |


## See Also
* [Warboy Target Models](https://www.notion.so/furiosa/Warboy-Target-Models-548fc60cb85d49be8c6f384acbc99815)
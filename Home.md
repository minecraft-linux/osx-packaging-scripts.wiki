You can build the launcher package by doing the following:
```
brew install cmake p7zip libzip libuv protobuf python
pip3 install jinja2
./download_qt.sh
python3 __main__.py --qt-path qt/*/*/ --dmg
```
It's possible to use a brew-based Qt installation, but it's highly recommended to use the qt download script or an official Qt package instead, because if you use the brew one the package won't run on other systems.
# Welcome to the cold zhihu

## python2安装pyinstaller报错
python2安装pyinstaller时会报错，这是因为pyinstaller4与python2不兼容，这时候需要指定pyinstaller版本进行安装。
```
pip install pyinstall==xxx
```

## pyinstaller使用时报UnicodeDecodeError
```
Traceback (most recent call last):
  File "E:\python2.7\Scripts\pyinstaller-script.py", line 11, in <module>
    load_entry_point('PyInstaller==3.2.1', 'console_scripts', 'pyinstaller')()
  File "e:\python2.7\lib\site-packages\PyInstaller\__main__.py", line 90, in run
    run_build(pyi_config, spec_file, **vars(args))
  File "e:\python2.7\lib\site-packages\PyInstaller\__main__.py", line 46, in run_build
    PyInstaller.building.build_main.main(pyi_config, spec_file, **kwargs)
  File "e:\python2.7\lib\site-packages\PyInstaller\building\build_main.py", line 788, in main
    build(specfile, kw.get('distpath'), kw.get('workpath'), kw.get('clean_build'))
  File "e:\python2.7\lib\site-packages\PyInstaller\building\build_main.py", line 734, in build
    exec(text, spec_namespace)
  File "<string>", line 28, in <module>
  File "e:\python2.7\lib\site-packages\PyInstaller\building\api.py", line 388, in __init__
    self.console, self.uac_admin, self.uac_uiaccess)
  File "e:\python2.7\lib\site-packages\PyInstaller\utils\win32\winmanifest.py", line 1038, in create_manifest
    manifest = ManifestFromXMLFile(filename)
  File "e:\python2.7\lib\site-packages\PyInstaller\utils\win32\winmanifest.py", line 999, in ManifestFromXMLFile
    manifest.parse(filename_or_file)
  File "e:\python2.7\lib\site-packages\PyInstaller\utils\win32\winmanifest.py", line 753, in parse
    self.load_dom(domtree, False)
  File "e:\python2.7\lib\site-packages\PyInstaller\utils\win32\winmanifest.py", line 721, in load_dom
    (self.filename, manifest.name))
UnicodeDecodeError: 'ascii' codec can't decode byte 0xd7 in position 3: ordinal not in range(128)
```
在第721行，找到`(self.filename, manifest.name)`修改为`(str(self.filename), str(manifest.name))`
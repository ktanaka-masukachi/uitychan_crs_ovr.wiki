## Candy Rock StarをOculus対応したメモ

### 素材
ユニティちゃんライブステージ！ -Candy Rock Star-  
http://unity-chan.com/download/releaseNote.php?id=CandyRockStar  
GitHub  
https://github.com/unity3d-jp/unitychan-crs

### 開発環境
OS Windows 10 Home 64bit
CPU Intel Core-i7 4GHz  
RAM 16.0GB  
Graphic NVIDIA GeForce GTX 980  
VRAM 1.2GB  
Oculus Rif Version 708  
Unity 5.3.51f

### 手順
上記のリンクよりユニティちゃんライブステージをダウンロードする。  
ダウンロードが完了したらScenes/Main.unityを起動。Unity4.xから5.x用のプロジェクトに切り替える処理が実行される。  
この状態で正常に実行されるか確認しておく。

OculusのDeveloper CenterからUnity用のアセットをダウンロードする   
Engine Integration　-> Oculus Utilities for Unity 5 V1.5.0  
https://developer.oculus.com/downloads/

ダウンロードしたアセットを実行するとAssets/OVRが作成される。  
今回はOVR/PrefabsのOVRCameraRigを利用してOculusの動きにカメラが追従するように対応する。

Hierarchy上のStage Directorを見るとMusicPlayerとMainCameraRigの２つのprefabが設定されているが、このMainCameraRigをOVRCameraRigをに差し替える。この後細かい座標の調整などはあるが、カメラの対応はこれで終了。

次にビルド時の設定を行う。  
File->Build Settings -> player settings  
Setting for PC, Mac & Linux Standalone ->
Other Settings  

- Rendering -> Virtual Reality Supprtのチェックを入れる。  
このチェックを入れるだけでUnityがOculusをサポートする。

試しにこの状態で実行するとUnityのConsoleには下記のWarningが表示された。Oculus側は音は鳴るものの画面は真っ暗。

```
VR rendering requires Direct3D11. Your graphics device: Direct3D9
```

どうやらDirect3D11以上じゃないとVR Randeringできない様子
- Rendering -> Graphic APIs for WindowsにはDirect3D9のみ設定されていたのでDirect3D11を追加してDirect3D9より上になるように設定する。  
なお、Auto Graphics API for Windowsにチェックを入れると自動で最適なAPIを選択してくれるのでこちらを選択しても良い。

最後にOVRCameraRigの位置調整を行う。  
取り急ぎInspacterからTranform(0, 1.5, 3)を、Rotaion(0, -180, 0)を設定する。  
MainCameraRigは原点で問題ない位置だが、OVRCameraRig調整する必要がありこちらの詳細は現在調査中。

UnityEditorから実行してConsoleに下記のログが表示されれば成功

```
Unity v5.3.5f1, Oculus Utilities v1.5.0, OVRPlugin v1.3.2, SDK v1.6.0.
```

Oculusのアプリが立ち上がりOculusからユニティちゃんのダンスを至近距離で見ることができるはず。  
もっと近くで見たい場合はTransformのZの値を調整してどうぞ。

### 参考
DeveloperCenterのリンクとか  
http://tips.hecomi.com/entry/20130624/1372083555

Unity本家ドキュメント  
http://docs.unity3d.com/ja/current/Manual/VRDevices-Oculus.html

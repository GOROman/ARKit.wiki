[ARKit](https://developer.apple.com/documentation/arkit)

Framework
# ARKit

Integrate iOS device camera and motion features to produce augmented reality experiences in your app or game.

iOSデバイスのカメラとモーション機能を統合して、アプリやゲームで拡張現実体験を実現します。

# Overview

Augmented reality (AR) describes user experiences that add 2D or 3D elements to the live view from a device's camera in a way that makes those elements appear to inhabit the real world. ARKit combines device motion tracking, camera scene capture, advanced scene processing, and display conveniences to simplify the task of building an AR experience. You can create many kinds of AR experiences with these technologies using the front or rear camera of an iOS device.

拡張現実（AR）とは、デバイスのカメラからのライブビューに 2D または 3D の要素を追加して、それらの要素が現実世界に存在しているように見えるようにするユーザー体験のことです。ARKit は、デバイスのモーショントラッキング、カメラシーンキャプチャ、高度なシーン処理、ディスプレイの便利な機能を組み合わせて、AR 体験を構築するタスクを簡素化します。これらの技術を使って、iOSデバイスのフロントカメラやリアカメラを使って、さまざまな種類のAR体験を作ることができます。


# Topics

## Essentials

### [Choosing Which Camera Feed to Augment](https://developer.apple.com/documentation/arkit/choosing_which_camera_feed_to_augment)

Augment the user's environment through either the front or back camera.

前面または背面カメラのいずれかでユーザーの環境を拡張します。

### Verifying Device Support and User Permission

Check whether your app can use ARKit and respect user privacy at runtime.

アプリがARKitを使用できるかどうか、実行時にユーザーのプライバシーを尊重できるかどうかをチェックします。

### Managing Session Lifecycle and Tracking Quality

Keep the user informed on the current session state and recover from interruptions.

### class ARSession

The main object you use to control an AR experience.

### class [[ARConfiguration]]

An object that defines the particular ARKit features enabled in your session at a given time.

セッションで有効になっている特定の ARKit 機能を定義するオブジェクト。


### class ARAnchor

A position and orientation of something of interest in the physical environment.


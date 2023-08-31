# 作弾設計挙動

難易度:甚易

自由な挙動をする弾丸を作成しましょう。

## 第一、作弾品目

1. 起動 Visual Studio
1. 索 Assets > Cactus2 > Models
1. 左クリック
1. 追加 > 新しい項目
1. 好きな名前で作成品目[^1]

[^1]:名前は`BulletXxx.cs`を推奨する。

## 第二、作弾級目

作ったファイルに以下のコードを謄しましょう。

```CSharp
#nullable enable
using UnityEngine;
using System;
using static System.MathF;
using static Utils;

public class BulletXxx : Bullet
{
  public override void Update(float deltaTime)
  {
    // 記挙動於此。
  }
}
```
宜置換Xxx爲適名。

## 第三、加工

クラスを自由に変更しましょう。

### 例其一、落下

```CSharp
```

### 例其二、追尾

```CSharp
```

了。続之、
---

弾は出来ても対応する武器がないと撃てません。

武器作成に進んでください。
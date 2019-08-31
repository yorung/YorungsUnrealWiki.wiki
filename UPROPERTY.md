## UPROPERTY の役割は主に２つ

* シリアライズ
* UObjectの参照保持


## UPROPERTYのその他役割

* レプリケーション
* 初期化、UPROPERTYだけ書いても0やnullptrで初期化されます（UCLASSの場合、USTRUCTの場合は制限あり）


## シリアライズ

* BPクラスを派生したり、レベルに配置したときプロパティを編集可能にする
* int32, FString, FName, float
* 値の範囲を指定したり（制限値とスライダ値は別）


## シリアライズ応用

* TSubclassOfで、派生したBPクラス型をC++から扱う事ができる


## 注意

* UPROPERTYを追加や削除してホットリロードするとしばしばエラーが出る。その時はエディタ再起動が正解。

## 参照保持

* UObjectを参照してGCを防ぐ
* シリアライズしたくないが参照保持したいならTransient
* UPROPERTYで参照されていないとUObjectはGCされる
* スマートポインタとは違う。参照中でも任意タイミングで破棄とGCが可能
* 死んだ（Destroyされた）UObjectかをIsValidで安全に確認できる。基本、ダングリングポインタが発生しない。
* UObjectを生ポインタで保持するのは危険。UPROPERTYか、TWeakObjectPtrで参照する

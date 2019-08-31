## 強制的にGC実行
* OBJ GC
* ForceGarbageCollection

## GCを実行する場所

* GarbageCollection.cpp
* UnrealEngine.cpp
* UEngine::ConditionalCollectGarbage
* UEngine::PerformGarbageCollectionAndCleanupActors
* IncrementalPurgeGarbage

## UObjectのGC関連メソッド

* UObject::AddReferencedObjects .... WITH_EDITORの場合のみ実装
* UObject::CallAddReferencedObjects
* UClass::CallAddReferencedObjects
* UClass::ClassAddReferencedObjects
* UObjectBaseUtility::AddToRoot

## その他
* FReferenceFinder
* TFastReferenceCollector
* NewObjectのときにRF_MarkAsRootSetフラグを指定するとGCされない（AddToRootと同じ効果）
* GUObjectArray ... すべてのオブジェクトを保持する場所？
* 強制GC ... https://answers.unrealengine.com/questions/11348/force-garbage-collection.html

## UPROPERTYで参照しているUObjectはどのようにGCから外されているか
* .gen.cppにはConstructUClassを呼び出しており、ここでConstructUPropertiesを呼ぶ。これによりUPROPERTY宣言したプロパティはUClassから列挙できるようになる。（UStruct::PropertyLink等から辿れるようになる）
* ConstructUPropertiesという関数があり、UPropertyクラスを複数作っている。UProperty::InitがUStruct::AddCppPropertyを呼び出しており、UPropertyをリンクドリストに追加する。UStruct::Childrenがリンクドリストの先頭と思われる。
* UStruct::Children起点のAddReferencedObject関数があると思ったが... UStruct::AddReferencedObjectsでWITH_EDITORの場合のみChildren起点でリファレンスを収集しているように見える
* AActor::AddReferencedObjectsを見ると、This->OwnedComponentsを参照しているオブジェクトとして登録している。（UActorComponent型）
* UClassのAddReferencedObjectsが収集するのはUObjectPropertyであり、AActor::AddReferencedObjectsが収集するリソースの実体とは異なることは注意。
* TFastReferenceCollectorがスレッドから実行されるリファレンス収集の実体。適当なUObjectを継承したクラスを作ってAddReferencedObjectsをオーバーライドするとスレッドから呼ばれるのがわかる。（ブレークポイントを置いてobj gcコマンドで検証）
* UClassが参照するUObjectPropertyを調べる方法は以下の通り。

`
// UClassが参照するUObjectの調べ方

TArray<UObject*> ObjectReferences;

FReferenceFinder c(ObjectReferences, nullptr, false, true, false, true);

GetClass()->AddReferencedObjects(this, c); // thisはアクタ

// AddReferencedObjects(this, c); // これはアクタのAddrefrencedObjectを呼ぶが、GetClass()->AddReferencedObjects内部で同じことをすると思われる`
GCの参照を辿る場所

## GCを実行する場所

* GarbageCollection.cpp
* UnrealEngine.cpp
* UEngine::ConditionalCollectGarbage
* UEngine::PerformGarbageCollectionAndCleanupActors
* IncrementalPurgeGarbage
* FReferenceFinder

## UObjectのGC関連メソッド

* UObject::AddReferencedObjects .... WITH_EDITORの場合のみ実装
* UObject::CallAddReferencedObjects
* UClass::CallAddReferencedObjects
* UClass::ClassAddReferencedObjects
* UObjectBaseUtility::AddToRoot

## その他
* NewObjectのときにRF_MarkAsRootSetフラグを指定するとGCされない（AddToRootと同じ効果）
* GUObjectArray ... すべてのオブジェクトを保持する場所？
* 強制GC ... https://answers.unrealengine.com/questions/11348/force-garbage-collection.html
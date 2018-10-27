GCの参照を辿る場所

## GCを実行する場所

* GarbageCollection.cpp
* UnrealEngine.cpp
* UEngine::ConditionalCollectGarbage
* UEngine::PerformGarbageCollectionAndCleanupActors
* IncrementalPurgeGarbage

## UObjectのGC関連メソッド

* UObject::AddReferencedObjects
* UObject::CallAddReferencedObjects
* UClass::CallAddReferencedObjects
* UClass::ClassAddReferencedObjects
* UObjectBaseUtility::AddToRoot

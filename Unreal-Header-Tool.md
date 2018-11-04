## GENERATED_BODY() のしくみ

* GENERATED_BODYマクロは ObjectMacros.h で定義されており、結局は*generated.hで生成されたコードを展開する。
* GENERATED_BODYマクロを書いた位置にはファイル名やGENERATED_BODYが書かれた行数などが織り込まれたシンボルに置き換えられ、別のクラス用のGENERATED_BODYが間違って展開されないようになっている
* TestUProperty/Source/TestUProperty/TestUPropertyCharacter.h というファイルの14行目に書いたGENERATED_BODY()は、TestUProperty_Source_TestUProperty_TestUPropertyCharacter_h_14_GENERATED_BODYというマクロに展開される。
* GENERATED_BODYは *_PRIVATE_PROPERTY_OFFSET, *_RPC_WRAPPERS, *_INCLASS, *_STANDARD_CONSTRUCTORSに展開される

## *_INCLASS
* DECLARE_CLASSが書かれいる。DECLARE_CLASSマクロそのものはObjectMacros.h に定義されている
* 派生元クラスをSuperの名前でtypedef
* 自分自身をThisClassという名前でtypedef
* StaticPackageというメソッドが定義され、例えば TEXT("/Script/TestUProperty") のような文字列を返す
* operator newが定義され、StaticAllocateObjectという関数が内部で呼ばれる
* UClass*を返すStaticClassが定義される

## *_STANDARD_CONSTRUCTORS
* FObjectInitializer１つを引数に取るコンストラクタが定義される

## IMPLEMENT_CLASS
* これは、.gen.cppに書かれる。IMPLEMENT_CLASSマクロそのものはObjectMacros.h に定義されている
* UObject::AddReferencedObjects, AActor::AddReferencedObjects等がそれぞれstaticで定義されている。これらはIMPLEMENT_CLASSによって定義されたUClassが関数ポインタとして保持している。

## UPROPERTYで参照しているUObjectはどのようにGCから外されているか
* ConstructUPropertiesという関数があり、UPropertyクラスを複数作っている。UProperty::InitがUStruct::AddCppPropertyを呼び出しており、UPropertyをリンクドリストに追加する。UStruct::Childrenがリンクドリストの先頭と思われる。
* .gen.cppにはConstructUClassを呼び出しており、ここでConstructUPropertiesを呼ぶ。
* UStruct::Children起点のAddReferencedObject関数があると思ったが... UStruct::AddReferencedObjectsでWITH_EDITORの場合のみChildren起点でリファレンスを収集しているように見える
* AActor::AddReferencedObjectsを見ると、This->OwnedComponentsを参照しているオブジェクトとして登録している。（UActorComponent型）
* Actorのインスタンスは一つのUClassを参照するが、そのUClassクラスが参照するアセットを直接参照はしていないはず。Actorのインスタンスが増えてもクラスは１つなので、Actorを個別に何を参照しているかを調べにはいかないはず。

* Actorが参照するUObjectとUClassが参照するUObjectをそれぞれ調べる方法は以下の通り。

`
// UClassが参照するUObjectの調べ方
TArray<UObject*> ObjectReferences;
FReferenceFinder c(ObjectReferences, nullptr, false, true, false, true);
GetClass()->AddReferencedObjects(GetClass(), c);
`

`
// Actorが参照するUObjectの調べ方
TArray<UObject*> ObjectReferences;
FReferenceFinder c(ObjectReferences, nullptr, false, true, false, true);
AddReferencedObjects(this, c);
`
## Outerについて

NewObjectの最初の引数がOuter。Outerを指定しておくことで、UObjectからGetWorldが使えるようになるのが主なメリット。

## NewObjectについて

NewObjectでは必ずテンプレート型で返すUObjectの型を指定します。

NewObjectは省略可能な引数を全て省略した場合、３種類に分けられます。

NewObject<T>()
NewObject<T>(Outer, Name)
NewObject<T>(Outer, Class)

ちなみに、いずれも StaticConstructObject_Internal を呼び出しています。
Outerは指定したほうが便利と思われるため、NameかClassを指定します。
BPクラスを生成する場合は必然的にClass指定になります。
C++のクラスを生成する場合は、Tと同じ型のStaticClassかNAME_Noneを指定しておくのが面倒ではなくて良いかと思います。

## WorldContextについて

UObject等から直接派生してきた場合は、以下ノードの配置ができなくなる。
- Construct Object from Class
- Spawn Actor from Class
- meta=(WorldContext="...")が指定されているUFUNCTION

'WorldContext'と認められるオブジェクトは上記が配置可能。

具体的には、UObject::ImplementsGetWorld がtrueを返すようにGetWorldを実装すればいい。

https://answers.unrealengine.com/questions/417980/blueprint-functions-not-accessible-from-uobject-de.html に詳しい。

また、GetWorldはエディタのみ実装すれば良いため、以下のようにする。

`#if WITH_EDITOR
	virtual UWorld* GetWorld() const override { return HasAllFlags(RF_ClassDefaultObject) ? nullptr : Super::GetWorld(); }
#endif`







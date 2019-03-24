### GameplayAbility

* GameplayAbilityプラグインとして提供
* UAbilitySystemComponentをキャラに追加して使う
* ActionRPGというサンプルが提供されている

### UGameplayAbility

* プリフィクス GA_*
* アニメーションモンタージュをプロパティに持つ
* アビリティタグでアビリティ発動排他処理やキャンセルを制御可能
* 命名規則：GA_[主体][武器]Melee
* 命名規則：GA_[主体]Skill[スキル名]
* 例: GA_PlayerAxeMelee
* 例: GA_PlayerSkillFireball
* 例: GA_GoblinMelee
* 例: GA_GoblinRange01
* 例: GA_SpiderMelee
* ActionRPGでは、URPGGameplayAbilityという継承クラスを使う。FGameplayTagをキー、UGameplayEffectを値としたTMapで複数の行動パターンを定義している

### AttributeSet

* UAttributeSetを継承したクラスを定義し、ゲーム毎に必要な要素を定義する

### UGameplayEffect

* プリフィクス GE_*
* プレイヤーのレベルに応じたダメージ量等の調整をCurve Tableを指定することで行うことも可能
* ModifiersとExecutionsがあり、プレイヤー初期値定義と行動（ダメージなど）両方に対応できる構造になっている
* 攻撃はExecutions、ポーションはModifiers
* プレイヤーの初期値のためのModifiersがあるのはレベルアップ対応のため。StartingStatsというCurveTableがそれを定義している

### コンボの実装

* モンタージュにNotifierが入っている。JumpSectionNSという。Notifierのインスタンスが次のセクションの名前を保持（複数保持可で、ランダムに遷移）
* JumpSectionNSがプレイヤーのEnableComboPeriodというbool変数を期間中trueにしている
* オートプレイ時にはJumpSectionNSの中でJumpSectionForComboという関数を呼んでいる
* JumpSectionNSがプレイヤーにselfを参照させており、プレイヤーはそれによって遷移先を取得しUAnimInstance::Montage_SetNextSectionを呼ぶ

### 攻撃の実装

* 攻撃の当たり判定ON/OFFはWeaponAttackNSというAnimNotifyStateが定義されており、コリジョンをON/OFFしているだけ
* WeaponAttackNSが操作するのはWeaponActorというアクタが持つカプセルコリジョン
* WeaponActorのOverlapでUAbilitySystemBlueprintLibrary::SendGameplayEventToActorという関数が呼ばれる。HitPauseで当たった瞬間世界の時間が遅くなっている

### Notifierなど

* BlockMovementInputNS ... 移動できなくなる。BP_PlayerControllerにbBlockedMovementとして実装
* UseItemNS ... アイテムが使用されるタイミング。実装はSendGameplayEventToActorをEventTagだけ引数に呼ぶ
* WeaponAttackNS ... 武器のコリジョンを有効化する。Overrapしたらターゲットを指定してSendGameplayEventToActorを呼ぶ

### その他

* FGameplayTagはGameplayTagsというモジュールで、プラグインではないエンジンの一部
* UGameplayTaskはGameplayTasksという、プラグインではないエンジンの一部
* ActionRPGでは、Abilitiesフォルダ以下にGA_*, GE_*, TargetType_* が格納されている

### GameplayAbility

* GameplayAbilityプラグインとして提供
* UAbilitySystemComponentをキャラに追加して使う


### UGameplayAbility

* プリフィクス GA_*
* アニメーションモンタージュをプロパティに持つ
* アビリティタグでアビリティ発動排他処理やキャンセルを制御可能
* ActionRPGでは、Abilitiesフォルダ以下に作っていた
* ActionRPG命名規則：GA_[主体][武器]Melee
* ActionRPG命名規則：GA_[主体]Skill[スキル名]
* 例: GA_PlayerAxeMelee
* 例: GA_PlayerSkillFireball
* 例: GA_GoblinMelee
* 例: GA_GoblinRange01
* 例: GA_SpiderMelee

### AttributeSet

* UAttributeSetを継承したクラスを定義し、ゲーム毎に必要な要素を定義する

### UGameplayEffect

* プリフィクス GE_*


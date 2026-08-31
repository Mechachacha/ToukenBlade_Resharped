# ToukenBlade_Resharped

NeoForge 1.21.1 addon for [SlashBlade: Resharped](https://github.com/0999312/SlashBlade_Resharped) (`1.21.1` branch) — 刀剣男士 manifestation system (Concept.md).

Template: NeoForged MDK (ModDevGradle 2.0.144, Gradle 9.2.1, Parchment 2024.11.17). See `TEMPLATE_LICENSE.txt`.

## Setup

- Java 21, `./gradlew` (9.2.1)
- Minecraft 1.21.1, NeoForge 21.1.235, Parchment 1.21.1-2024.11.17

```bash
# 1. SlashBlade jar: libs/ に置くか CurseMaven 経由 (build.gradle の compileOnly)
#    curse.maven:slashblade-resharped-1022428:6923610  (2.0.5)
#    CurseMaven失敗時は: libs/SlashBladeResharped-*.jar + build.gradle の flatDir を有効化

./gradlew build
./gradlew runClient
./gradlew runServer
```

## Structure

- `ToukenBladeMod` — `toukenblade_resharped` エントリ
- `ModItems` — `return_charm` (帰刀の札) `src/main/java/com/toukenblade/resharped/item/ReturnCharmItem.java:1`
- `ModEntities` — `touken_danshi` `src/main/java/com/toukenblade/resharped/entity/ToukenDanshiEntity.java:1`
- `ModAttachments` — `blade_id` / `owner_uuid` (Capability→Attachment)
- `ManifestationHandler` — 刀掛けフック (新規ブロックなし) `src/main/java/com/toukenblade/resharped/event/ManifestationHandler.java:1`
- `BladeMapping` — `data/toukenblade/manifestation_map.json` (displayName→bladeId)
- `neoforge.mods.toml` は `src/main/templates/META-INF/` で管理 (Concept 1.5/3.6: slashblade 必須依存 `AFTER`)

## Flow (Concept 3.x)

1. 名前付き抜刀剣 (金床改名 or loot) — `manifestation_map.json` が対象名を制御
2. SlashBlade刀掛けに設置→右クリック → `ToukenDanshiEntity` 顕現、刀は消費
3. `return_charm` をエンティティに使用 → 消滅して刀ItemStackに戻る (CUSTOM_DATAでHealth継承)
4. HP0 → `slashblade:proud_soul` 等の折れた刀ドロップ

## TODO

- 刀掛け BlockEntity の実読み取り/クリア (SlashBlade 1.21.1 のBEクラス特定後)
- SlashBlade API による blade stack 生成 (現在は registry lookup のみ)
- Brain Tasks (follow/guard/combat/idle)
- 破損刀の正確なID検証、マルチプレイ同期、上限数、モデル

---
Template mapping license: https://github.com/NeoForged/NeoForm/blob/main/Mojang.md | Docs: https://docs.neoforged.net/ | Discord: https://discord.neoforged.net/

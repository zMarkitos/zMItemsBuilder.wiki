# FullPvP Template 

```yml
# ==========================================================
#  zMItemsBuilder — FullPvP Template
# ==========================================================
#
#  Example configuration for FullPvP servers.
#
#  This template demonstrates:
#  - Reusable custom items
#  - Groups with levels and rarities
#  - Scalable enchantments
#  - Scalable attributes
#
#  Documentation:
#    https://github.com/zMarkitos/zMItemsBuilder/wiki
#
# ==========================================================

# Internal version (DO NOT MODIFY)
items-version: 1

raritys:
  special: "★★★&7★★"
  objects: "★★★★&7★"
  levels: ""

esthetic:
  name-template: "&f{item_type} &8▸ {prefix_item} {level}"
  enchant-format: "   {primary_color}• &f{enchant_name} {secondary_color}{level}"
  lore-template:
      - ""
      - " {primary_color}&l|&r {gradient:Enchantments:}"
      - "{enchants}"
heads-texture:
  fullpvp: ""
# List items
items:
  fullpvp_armor:
    mode: armor
    material: NETHERITE
    pieces: [helmet, chestplate, leggings, boots]
    name: "&f{item_type} &8▸ {prefix_item} {level}&r &8({secondary_color}🛡&8)"
    lore:
      - ""
      - " {primary_color}&l|&r {gradient:Enchantments:}"
      - "{enchants}"
    unbreakable: true
    enchants:
      protection:
        base: 4
        per-level: 5
        max: 60
      fire_protection:
        base: 4
        per-level: 5
        max: 60
      blast_protection:
        base: 4
        per-level: 5
        max: 60
      projectile_protection:
        base: 4
        per-level: 5
        max: 60
      mending:
        base: 4
        per-level: 5
        max: 60
    item-flags:
      - HIDE_ENCHANTS
    behavior-flags: []

  fullpvp_sword:
    mode: single
    material: NETHERITE_SWORD
    name: "&f{item_type} &8▸ {prefix_item} {level}&r &8({secondary_color}🗡&8)"
    lore:
      - ""
      - " {primary_color}&l|&r {gradient:Enchantments:}"
      - "{enchants}"
    unbreakable: true
    enchants:
      sharpness:
        base: 4
        per-level: 5
        max: 60
      mending:
        base: 4
        per-level: 5
        max: 60
      unbreaking:
        base: 4
        per-level: 5
        max: 60
    item-flags:
      - HIDE_ENCHANTS
    behavior-flags: []

  fullpvp_pickaxe:
    mode: single
    material: NETHERITE_PICKAXE
    item-type: "Pickaxe"
    name: "&f{item_type} &8▸ {prefix_item} {level}&r &8({secondary_color}⛏&8)"
    lore:
      - ""
      - " {primary_color}&l|&r {gradient:Enchantments:}"
      - "{enchants}"
    unbreakable: true
    enchants:
      efficiency:
        base: 4
        per-level: 5
        max: 60
      fortune: 1
      mending:
        base: 4
        per-level: 5
        max: 60
      unbreaking:
        base: 4
        per-level: 5
        max: 60
    item-flags:
      - HIDE_ENCHANTS
    behavior-flags: []

  fullpvp_tools:
    mode: tools
    material: NETHERITE
    pieces: [axe]
    name: "&f{item_type} &8▸ {prefix_item} &r &8({secondary_color}🪓&8)"
    lore:
      - ""
      - " {primary_color}&l|&r {gradient:Enchantments:}"
      - "{enchants}"
    unbreakable: true
    enchants:
      efficiency:
        base: 4
        per-level: 5
        max: 60
      mending:
        base: 4
        per-level: 5
        max: 60
      unbreaking:
        base: 4
        per-level: 5
        max: 60
    item-flags:
      - HIDE_ENCHANTS
    behavior-flags: []

# List the kits
groups:
  fullpvp1:
    rarity: fullpvp
    level: 1
    items:
      - fullpvp_armor
      - fullpvp_sword
      - fullpvp_pickaxe
      - fullpvp_tools

  fullpvp2:
    rarity: fullpvp
    level: 2
    items:
      - fullpvp_armor
      - fullpvp_sword
      - fullpvp_pickaxe
      - fullpvp_tools

  fullpvp3:
    rarity: fullpvp
    level: 3
    items:
      - fullpvp_armor
      - fullpvp_sword
      - fullpvp_pickaxe
      - fullpvp_tools
```
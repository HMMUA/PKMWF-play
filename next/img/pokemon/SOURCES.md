# 宝可梦立绘来源

根据用户提供的游戏草案，从同机已有 Godot 项目复制以下资源：

`D:\Godot\PokeCard\auto-card-battle\auto-card-battle\assets\pokemon\official_artwork`

文件：bulbasaur.png、charmander.png、charizard.png、squirtle.png、pikachu.png、cubone.png、wingull.png、lillipup.png、gastly.png。

2026-09-11 同源追加：vulpix.png、lapras.png、mimikyu.png、arboliva.png、glimmora.png、raichu.png、diglett.png、pelipper.png、palafin.png、palafin_hero.png（全能形态）。

2026-09-11 常规招式批次同源追加：ivysaur.png、charmeleon.png、wartortle.png、jigglypuff.png、ralts.png、heracross.png、roggenrola.png、ponyta.png。

2026-09-11 全属性批次追加 36 张立绘：eevee、snorlax、growlithe、magmar、vaporeon、blastoise、chikorita、sceptile、electabuzz、magnemite、swinub、dewgong、machop、lucario、koffing、drapion、trapinch、donphan、pidgeotto、skarmory、abra、espeon、scyther、beedrill、geodude、larvitar、misdreavus、duskull、dragonite、flygon、umbreon、houndour、aron、metagross、clefairy、gardevoir。

本批优先复用本机 `E:\GodotProjects\PokeCard\auto-card-battle\auto-card-battle\assets\pokemon\official_artwork` 的对应图片；缺少的图片取自 [PokeAPI/sprites 官方立绘目录](https://github.com/PokeAPI/sprites/tree/master/sprites/pokemon/other/official-artwork)，下载路径按全国图鉴编号匹配。仅复用图片素材，本项目的战斗和内容实现独立维护。名称、属性、体重、攻击、特攻、速度与可用特性由 [PokéAPI](https://pokeapi.co/docs/v2/) 核对，HP 与配招为本项目调试配置。

2026-09-12 最终进化批次追加 34 张立绘：venusaur、marowak、stoutland、gengar、ninetales、dugtrio、wigglytuff、gallade、gigalith、rapidash、jolteon、flareon、leafeon、glaceon、sylveon、arcanine、magmortar、meganium、electivire、magnezone、mamoswine、machamp、weezing、pidgeot、alakazam、scizor、kleavor、golem、tyranitar、mismagius、dusknoir、houndoom、aggron、clefable。仍优先复用上述 `E:\GodotProjects\PokeCard` 素材目录，缺失项从 PokeAPI/sprites 立绘目录按全国图鉴编号获取。进化终点通过 PokéAPI 物种与进化链接口逐项核对；准备脚本为 `tools/fetch_final_evolutions.ps1`。仅纳入普通形态，不包含地区、超级或超极巨形态。

2026-09-26 属性补齐与完整进化链追加 28 张普通形态立绘：oranguru、granbull、appletun、dracozolt、baxcalibur、dragapult、vikavolt、annihilape、scrafty、weavile、mothim、snubbull、applin、flapple、dipplin、hydrapple、frigibax、arctibax、dreepy、drakloak、grubbin、charjabug、mankey、primeape、scraggy、sneasel、burmy、wormadam。dragapult、vikavolt、scrafty、dreepy、drakloak、grubbin、charjabug、scraggy 复用上述本机素材；其余从 PokeAPI/sprites 的 `sprites/pokemon/other/official-artwork/{全国图鉴编号}.png` 获取。均核对为 475×475 透明 PNG。结草贵妇为草木蓑衣默认形态，未加入地区、超级、超极巨或其他外观形态。

2026-12-02 一般系进化链补齐追加 2 张普通形态立绘：herdier（#507 哈约克）、igglybuff（#174 宝宝丁），从 PokeAPI/sprites 的 `sprites/pokemon/other/official-artwork/{全国图鉴编号}.png` 获取。

这些资源用于本地宝可梦同人游戏原型。本工程未改动来源项目，也未新增资源授权声明。宝可梦形象及相关权利归其原权利人所有。

2026-12-03 补全进化链追加 12 张普通形态立绘：pidgey、bayleef、piloswine、machoke、haunter、kadabra、kirlia、boldore、pupitar、dusclops、magneton、lairon。从 PokeAPI/sprites 的 `sprites/pokemon/other/official-artwork/{全国图鉴编号}.png` 获取，均为 475×475 透明 PNG；攻击、特攻、速度、体重由 PokéAPI 核对，HP 按同一进化链前后形态插值。

2026-12-06 为没有宝可梦的特性追加 26 张立绘：grookey、thwackey、rillaboom、pincurchin、smoliv、dolliv、pawmi、pawmo、pawmot、popplio、brionne、primarina、fletchling、fletchinder、talonflame、starly、staravia、staraptor、bronzor、bronzong、rolycoly、carkol、coalossal、oddish、gloom、vileplume。来源同上（PokeAPI/sprites official-artwork，475×475 透明 PNG）；HP 按耐久（HP+防御+特防）换算。

2026-12-07 每个属性补到至少三条进化链、加入分支进化，追加 17 张立绘：munchlax、snorunt、glalie、froslass、riolu、skorupi、vibrava、beldum、metang、shuppet、banette、poochyena、mightyena、flabebe、floette、florges、bellossom。来源同上（PokeAPI/sprites official-artwork）；名称、属性、攻击、特攻、速度、体重由 PokéAPI 核对，HP 按耐久（HP+防御+特防）换算，并按同一进化链前后形态微调。

遗物图标（`public/img/items/`）：50 张道具图标取自 PokeAPI/sprites 的 `sprites/items/{道具英文名}.png`（多为 30×30 像素图，游戏内按最近邻放大）。

2026-12-09 为没有宝可梦的新特性配家族并平衡各属性数量，追加 38 张立绘：kecleon、oricorio（舞步风格）、gossifleur、eldegoss、tadbulb、bellibolt、buizel、floatzel、snover、abomasnow、timburr、gurdurr、conkeldurr、nidoran_m、nidorino、nidoking、drilbur、excadrill、natu、xatu、venonat、venomoth、tyrunt、tyrantrum、minior（流星形态）、litwick、lampent、chandelure、pawniard、bisharp、kingambit、magearna、togepi、togetic、togekiss、jangmoo、hakamoo、kommoo。来源同上（PokeAPI/sprites official-artwork，475×475 透明 PNG）；名称、属性、攻击、特攻、速度、体重由 PokéAPI 核对，HP 按耐久（HP+防御+特防）换算。

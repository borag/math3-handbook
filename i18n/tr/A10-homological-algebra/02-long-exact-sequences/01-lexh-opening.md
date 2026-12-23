---
title: "2 modülünde homoloji neyi bilir?"
source: content/A10-homological-algebra/02-long-exact-sequences/01-lexh-opening.md
source_hash: "320209af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tutmayan bir sayım

Serbest Abel gruplarının bir $C$ kompleksinin homoloji grupları
$$ H_0(C) = \mathbb{Z}, \qquad H_1(C) = \mathbb{Z}/2, \qquad H_2(C) = 0 , $$ {#eq:lexh-opening}
ve öteki hepsi $0$'dır. $C/2C$, terimleri $C_i/2C_i$ olan kompleks olsun. Onun homolojisi nedir?

Çabuk bir tahmin, cevabı $2$ modülünde indirger. $H_i(C)/2H_i(C)$ bölüm gruplarının $\mathbb{F}_2$ üzerindeki boyutları $1, 1, 0$'dır. Tahmin yanlıştır. Homolojisi @eq:lexh-opening olan en küçük kompleksi alın; bu,
$$ C\colon \quad 0 \to \mathbb{Z} \xrightarrow{\ 2\ } \mathbb{Z} \xrightarrow{\ 0\ } \mathbb{Z} \to 0 $$ {#eq:lexh-plane}
kompleksidir ve $2, 1, 0$ zincir derecelerindedir. $2$ modülünde iki dönüşüm de $0$'dır, dolayısıyla $C/2C$'nin homolojisinin boyutları $1, 1, 1$'dir. $C$'nin sınıfının olmadığı $2$ derecesinde bir sınıf vardır. @fig:lexh-opening iki cevabı gösterir.

::: figure fig:lexh-opening {fig=a10-lexh-opening width=0.95}
@eq:lexh-plane kompleksi için $C$'nin ve $C/2C$'nin homolojisi. $1$ derecesindeki $\mathbb{Z}/2$ grubu $2$ modülünde iki iz bırakır: biri kendi derecesinde, renkli olan öteki bir üst derecede.
:::

## Sınıf nereden gelir

$e$, $C_2$'nin üreteci olsun. Sınırı, $C_1$'in $u$ üretecinin $2$ katıdır. $C/2C$'de $2u = 0$ olduğundan, $e$ elemanı orada bir çevrimdir. $de$'yi $2$'ye bölebiliriz: $u = de/2$, $C$'nin bir çevrimidir ve sınıfı $H_1(C)$'de mertebesi $2$ olan elemandır.

Demek ki yeni $[e]$ sınıfı, $H_1(C)$'nin, kendisinden bir derece aşağıdaki bir elemanını hatırlar. Tarif şuydu: çevrimi $C/2C$'den $C$'ye kaldırın, $d$'yi uygulayın, $2$'ye bölün, sınıfı alın. Bu, komplekslerin şu kısa tam dizisi için yılan lemmasının tarifidir:
$$ 0 \to C \xrightarrow{\ 2\ } C \to C/2C \to 0 . $$ {#eq:lexh-two}
Modüllerin kompleksleri için bundan çıkan uzun tam dizi A6'dadır (@thm:exsq-long-exact) ve @exr:exsq-mod-two onu @eq:lexh-two dizisine uygular.

## Üç soru

1. Uzun tam dizi her Abel kategorisinde var mıdır ve bağlantı morfizmasını nasıl hesaplarız? Bunu @sec:lexh-sequence yanıtlar ve @sec:lexh-bockstein her $n$ için $H(C/nC)$'yi bulur.
2. Bağlantı morfizması $C$'nin kohomolojisinden $A[1]$'in kohomolojisine gider. Arkasında komplekslerin bir morfizması var mıdır? Genel olarak $C$'den çıkan böyle bir morfizma yoktur, ama $C$'ye kuazi izomorf olan koniden çıkan bir tane vardır (@sec:lexh-cone ve @sec:lexh-ses-cone).
3. Bir kısa tam dizideki üç kompleksten hangisi özeldir? Kohomolojide hiçbiri. @sec:lexh-rotation bunu kesinleştirir.

::: check chk:lexh-opening
1. $C$, $1$ ve $0$ zincir derecelerinde $\mathbb{Z} \xrightarrow{3} \mathbb{Z}$ olsun. $C$'nin, $C/2C$'nin ve $C/3C$'nin homolojisini bulun.
2. @eq:lexh-plane kompleksi için $H_i(C)$'lerin ranklarının alterne toplamını ve $H_i(C/2C)$'lerin boyutlarının alterne toplamını hesaplayın. Bunlar neden aynı olmak zorundadır?
:::

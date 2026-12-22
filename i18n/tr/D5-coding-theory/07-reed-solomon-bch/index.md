---
title: "Reed-Solomon ve BCH kodları"
source: content/D5-coding-theory/07-reed-solomon-bch/index.md
source_hash: "5e3cd736"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir leke bir karekodun bir köşesini kapatır, telefon yine de onu okur. Bir çizik kompakt diskin bir ucundan ötekine uzanır, müzik çalmayı sürdürür. İki durumda da bir kod kelimesinin bazı harfleri yanlıştır ya da kayıptır. Geri kalanlar iletiyi nasıl geri verebilir?

::: figure fig:rsb-opening {fig=d5-rsb-opening width=0.62}
$f = x^3 + 3x^2 + 1$ polinomunun $\mathbb{F}_{13}$ üzerinde $x = 1, \dots, 12$'deki 12 değeri. Bunlardan ikisi yolda değişmiştir. İçi boş noktalar, orada gönderilmiş olan değerlerdir.
:::

İleti bir polinomdur, kod kelimesi de onun değerlerinin listesidir (@fig:rsb-opening). Derecesi küçük olan bir polinomun az sayıda sıfırı vardır, dolayısıyla böyle iki liste birçok yerde farklıdır. Reed-Solomon kodlarını bu tek olgu verir. Uzaklıkları, Singleton sınırının izin verdiği en büyük uzaklıktır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Reed-Solomon koduyla hem değerlerle hem bölmeyle kodlamak ve iki yolun aynı kodu verdiğini ispatlamak;
- genelleştirilmiş bir Reed-Solomon kodunun dualini bulmak;
- BCH sınırını ispatlamak ve uzaklığı güvence altında olan bir BCH kodu kurmak;
- büyük bir cisim üzerindeki bir koddan küçük bir cisim üzerindeki bir koda geçmek ve dualini izle betimlemek;
- iki kodu zincirleyerek birleştirmek ve bir hata patlamasını serpiştirmeyle dağıtmak.

## Ön koşullar

A4'ten köklerin sayısı üzerindeki sınır (@thm:pring-roots), A2'den Lagrange interpolasyonu (@prop:dual-lagrange) gerekir. Bölüm 4'ten Singleton sınırı ve MDS kodları gerekir. Bölüm 5'ten iz ve $V_j = v(\alpha^j)$ dönüşümü (@def:ffc-fourier), Bölüm 6'dan devirli bir kodun tanımlayıcı kümesi (@thm:cycc-zeros) gerekir.

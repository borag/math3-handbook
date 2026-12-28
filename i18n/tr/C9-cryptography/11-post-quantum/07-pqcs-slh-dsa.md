---
title: SLH-DSA
source: content/C9-cryptography/11-post-quantum/07-pqcs-slh-dsa.md
source_hash: "1022a978"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 8 yalnızca bir özet fonksiyonundan imzalar kurdu: tek mesaj için Lamport şeması (@def:dsig-lamport), onu kısaltan Winternitz zincirleri (@alg:dsig-winternitz) ve birçok mesaj için bir tek seferlik anahtarlar Merkle ağacı (@thm:dsig-merkle-many). Ağacın bir zayıf noktası vardır. İmzalayan bir sayaç tutmalı ve bir anahtarı hiçbir zaman iki kez kullanmamalıdır. FIPS 205 sayacı kaldırır [@fips205]. Şeması anahtarı, bir tekrarın seyrek olacağı kadar çok anahtar arasından, mesajın özetiyle seçer ve en alta, birkaç tekrara dayanan bir şema koyar. NIST, güvenliğinin “özet fonksiyonları için ters görüntü bulmanın varsayılan zorluğuna ve aynı özet fonksiyonlarının ilişkili birkaç özelliğine dayandığını” belirtir. @sec:pqcs-opening kısmındaki genel kuantum araması, her aramaya olduğu gibi bu problemlere de uygulanır.

## Zincirler ve ağaçlar

FIPS 205, $w = 16$ tabanıyla ve $n = 16$, $24$ ya da $32$ olmak üzere $n$ baytlık özetlerle Winternitz zincirleri kullanır. $2n \cdot 15 \le 960 < 16^3$ olduğundan bu, @alg:dsig-winternitz içinde mesaj için $L_1 = 8n/4 = 2n$, sağlama toplamı için $L_2 = 3$ basamak verir. Demek ki bir tek seferlik anahtarın zincir sayısı şudur:
$$ \mathrm{len} = 2n + 3 $$ {#eq:pqcs-len}
ve bir tek seferlik imza $\mathrm{len} \cdot n$ bayttır. Her zincirin her adımı, açık bir tohumla ve zinciri ve adımı belirten bir adresle alınan özettir, bu yüzden adımlar, Bölüm 8'in istediği gibi, farklı fonksiyonlardır.

Yüksekliği $h'$ olan bir ağaç, böyle $2^{h'}$ tek seferlik anahtarın açık anahtarlarını bir Merkle ağacında (@def:hmsg-merkle-tree) özetler. Yapraklarından biriyle atılan bir imza, bir tek seferlik imzadan ve köke giden, $h'$ özetlik yoldan oluşur. $(\mathrm{len} + h') \, n$ bayttır. FIPS 205 bu ağaca XMSS der.

::: definition def:pqcs-hypertree (Hiperağaç)
$d \ge 1$ ve $h' \ge 1$ olsun ve $h = d h'$ koyun. $d$ katmanlı bir hiperağaç, yukarıdaki gibi, yüksekliği $h'$ olan ağaçların bir ailesidir. $d - 1$ katmanında, kökü açık anahtar olan tek bir ağaç vardır. $j < d - 1$ katmanında $2^{(d - 1 - j) h'}$ ağaç vardır. $j$ katmanındaki $i$ ağacının kökünü, $j + 1$ katmanındaki $\lfloor i / 2^{h'} \rfloor$ ağacının $i \bmod 2^{h'}$ yaprağındaki tek seferlik anahtar imzalar. 0 katmanının $2^h$ yaprağı şemanın değerlerini imzalar. Bir değer, 0 katmanındaki $i$ ağacının $\ell$ yaprağında imzalansın. Onun hiperağaç imzası, o yapraktan açık anahtara kadar çıkan yol üzerindeki $d$ ağaç imzasının listesidir.
:::

Bir hiperağaç imzası $(h + d \cdot \mathrm{len}) \, n$ bayttır: $d$ tek seferlik imza ve $h'$ özetlik $d$ yol. Ağaçlar hiçbir zaman saklanmaz. Bütün gizli değerler bir tohumdan gelir ve imzalayan, yol üzerindeki $d$ ağacı her seferinde hesaplar. Bu, imza başına $d \cdot 2^{h'}$ tek seferlik açık anahtara mal olur. Küçük (small) için s harfini taşıyan kümelerde $d = 7$ ya da $8$'dir ve ağaçlar büyüktür; hızlı (fast) için f harfini taşıyanlarda çok sayıda küçük ağaç vardır. Bu sayı 128s kümesi için $7 \cdot 2^9 = 3584$, 128f için $22 \cdot 2^3 = 176$ tek seferlik anahtardır. @fig:pqcs-hypertree küçük bir hiperağaç gösterir.

::: figure fig:pqcs-hypertree {fig=c9-pqcs-hypertree width=1.0}
Yüksekliği $h' = 2$ olan ağaçlardan $d = 3$ katmanlı bir hiperağaç; yani 1, 4 ve 16 ağaç ve en altta $2^6 = 64$ yaprak. İşaretli yol, en üstteki ağacın 1 yaprağından, 1 katmanındaki 1 ağacının 2 yaprağından ve 0 katmanındaki $1 \cdot 4 + 2 = 6$ ağacının 1 yaprağından geçer. O yaprak, burada üç ağaçlı olan bir FORS anahtarının açık anahtarını imzalar. Standart, 7 ile 22 arasında $d$ değerleri kullanır.
:::

## Birkaç mesaj için bir anahtar

0 katmanının yaprakları mesajı imzalamaz. Her biri, bir anahtarla birkaç mesaj imzalayabilen bir şemanın açık anahtarını imzalar.

::: definition def:pqcs-fors (FORS)
$k$, $a$ ve $n$ pozitif tam sayılar ve $t = 2^a$ olsun. Bir FORS (rastgele alt kümeler ormanı, forest of random subsets) anahtarının, $0 \le i < k$ ve $0 \le j < t$ için, her biri $n$ bayt olan $k t$ gizli $x_{i,j}$ değeri vardır. $x_{i,0}, \dots, x_{i,t-1}$'in özetleri, kökü $r_i$ olan bir $T_i$ Merkle ağacının yapraklarıdır ve açık anahtar, $(r_0, \dots, r_{k-1})$'in özetidir. Bir mesaj, her biri $a$ bitlik $k$ sayı, $b_0, \dots, b_{k-1}$, olarak okunan $k a$ bitlik bir dizgidir.
:::

::: algorithm alg:pqcs-fors (FORS ile imzalama ve kontrol)
1. $b_0, \dots, b_{k-1}$ sayılarını imzalama: her $i$ için $x_{i, b_i}$'yi ve $T_i$'nin $b_i$ yaprağından köküne giden, $a$ özetlik yolu verin
2. kontrol: her $i$ için $x_{i, b_i}$ değerinin özetini alın ve yol boyunca bir $r'_i$ köküne çıkın
3. $\quad$ $(r'_0, \dots, r'_{k-1})$'in özetini alın ve sonucu açık anahtarla karşılaştırın
:::

Bir FORS imzası $k(1 + a) \, n$ bayttır. SLH-DSA'nın içinde son adım karşılaştırma yapmaz: hesaplanan anahtar, hiperağaç imzasının imzalaması gereken değerdir ve kararı o imzanın kontrolü verir. Bir FORS anahtarı bir **birkaç seferlik imza** (few-time signature) şemasıdır: aynı anahtarla ikinci bir imza onu hemen kırmaz ve tehlike her imzayla büyür. FIPS 205, güvenliğinin “imza sayısı arttıkça yavaş yavaş azaldığını” söyler.

Kaba bir sayım bunun nedenini gösterir. Düzgün dağılımlı mesajlar üzerinde $r$ imzadan sonra, bir $T_i$ ağacı $t$ gizli değerinden en çok $r$ tanesini göstermiştir. Yalnızca gösterilmiş değerleri kullanan bir taklitçi, düzgün dağılımlı yeni bir mesajı ancak her $b_i$ gösterilmiş bir değere isabet ederse imzalayabilir; bunun olasılığı en çok $(r/t)^k$'dir. $k = 14$ ve $a = 12$ olan 128s kümesi için bu, $r = 1$ için $2^{-168}$, $r = 8$ için $2^{-126}$'dır. Bir taklitçi birçok mesaj da deneyebilir ya da özeti aynı olan ikinci bir değer bulabilir. @exr:pqcs-fors-count kesin dağılımı sorar.

## Şema

FIPS 205'in imza şemasına **SLH-DSA** denir. Bir imza, mesajın rastgeleleştirilmiş bir özetinin bir parçası üzerinde bir FORS imzası ve FORS açık anahtarı üzerinde bir hiperağaç imzasıdır; FORS anahtarını özetin kalanı seçer. Bir gizli anahtarda $n$ baytlık dört değer vardır: bütün gizli değerlerin tohumu, bir sözde rastgele fonksiyonun anahtarı, açık bir tohum ve en üstteki ağacın kökü. Açık anahtar, açık tohum ve köktür, yani $2n$ bayttır. Bir $M$ mesajını imzalamak için:

1. sözde rastgele fonksiyonun anahtarından, yeni rastgele baytlardan ve $M$'den $n$ baytlık bir $R$ rastgeleleştiricisi hesaplayın;
2. $R$, açık anahtar ve $M$'nin özetini alın ve onu FORS için $k a$ bitlik bir mesaja, $h - h'$ bitlik bir ağaç indisine ve $h'$ bitlik bir yaprak indisine bölün;
3. $k a$ bitlik mesajı 0 katmanının o yaprağındaki FORS anahtarıyla imzalayın;
4. bu FORS anahtarının açık anahtarını imzasından hesaplayın ve onu hiperağaçla imzalayın;
5. $R$'yi, FORS imzasını ve hiperağaç imzasını verin.

Doğrulayıcı özeti $R$'den, FORS açık anahtarını FORS imzasından, kökü hiperağaç imzasından yeniden hesaplar ve kökü açık anahtarla karşılaştırır. İmzalayan durum tutmaz: yaprak özetten gelir ve aynı $R$ ile aynı mesaj her zaman aynı yaprağı alır. Bir anahtar çiftinin $2^{63}$ ile $2^{68}$ arasında değişen $2^h$ FORS anahtarı vardır. NIST parametre kümelerini, anahtar başına en çok $2^{64}$ imza için tasarladı [@fips205]. $2^{64}$ imza ve $2^{63}$ FORS anahtarıyla bir FORS anahtarı ortalama iki kez kullanılır. En alttaki birkaç seferlik şemanın nedeni budur.

::: proposition prop:pqcs-slh-sizes (Bir imzanın boyutu)
Parametreleri $n$, $h$, $d$, $a$, $k$ ve $w = 16$ olan SLH-DSA'nın bir imzasının boyutu şudur:
$$ \big(1 + k(1 + a) + h + d \cdot \mathrm{len}\big) \, n \quad \text{bayt; burada } \mathrm{len} = 2n + 3 . $$ {#eq:pqcs-slh-size}
FIPS 205'in altı parametre kümesi için bu, aşağıdaki tablonun son sütunundaki boyutları verir.
:::

İspat @exr:pqcs-slh-sizes alıştırmasıdır.

| küme | $n$ | $h$ | $d$ | $h'$ | $a$ | $k$ | açık anahtar | imza |
|---|---|---|---|---|---|---|---|---|
| 128s | 16 | 63 | 7 | 9 | 12 | 14 | 32 | 7856 |
| 128f | 16 | 66 | 22 | 3 | 6 | 33 | 32 | 17 088 |
| 192s | 24 | 63 | 7 | 9 | 14 | 17 | 48 | 16 224 |
| 192f | 24 | 66 | 22 | 3 | 8 | 33 | 48 | 35 664 |
| 256s | 32 | 64 | 8 | 8 | 14 | 22 | 64 | 29 792 |
| 256f | 32 | 68 | 17 | 4 | 9 | 35 | 64 | 49 856 |

Parametreler ve bayt cinsinden boyutlar FIPS 205'in Tablo 2'sindekilerdir. 128, 192 ve 256 bitlik kümeler @sec:pqcs-opening kısmındaki 1, 3 ve 5 kategorilerindedir. Her küme hem SHA-2 hem SHAKE ile vardır, bu yüzden toplam 12 küme vardır.

::: example ex:pqcs-slh-128s (Terim terim, SLH-DSA-128s'nin bir imzası)
128s kümesi için $n = 16$'dır, bu yüzden @eq:pqcs-len gereğince $\mathrm{len} = 35$'tir. $R$ rastgeleleştiricisi 16 bayttır. FORS imzasında $k = 14$ gizli değer ve $a = 12$ özetlik 14 yol, yani $14 \cdot 13 \cdot 16 = 2912$ bayt vardır. Hiperağaç imzasında $35 \cdot 16 = 560$ baytlık $d = 7$ tek seferlik imza ve 9 özetlik 7 yol, birlikte $(63 + 7 \cdot 35) \cdot 16 = 4928$ bayt vardır. Toplam $16 + 2912 + 4928 = 7856$ bayttır. Açık anahtar 32 bayttır. Özet, FORS için $14 \cdot 12 = 168$ bit, ağaç için $63 - 9 = 54$ bit ve yaprak için 9 bit tutar.
:::

İmzalar büyüktür. 256 bitlik bir asal modülünde iki sayının $(e, s)$ ikilisi olarak gönderilen bir Schnorr imzası (@def:dsig-schnorr) 64 bayttır; SLH-DSA'nın en küçük kümesi ise 7856 bayt gerektirir. 32 ile 64 bayt arasındaki açık anahtarlar üç standardın en küçükleridir. Şema kafeslere değil, yalnızca özet fonksiyonuna dayanır. NIST, FIPS 205'in arkasındaki şema olan SPHINCS+'ı seçtiğinde ona bu nedenle “yedek olarak değerli” dedi: şema, diğer seçimlerden farklı bir matematik yaklaşımına dayanır [@nistpqc2022].

::: check chk:pqcs-slh
1. 256s kümesinin bir tek seferlik anahtarının kaç zinciri vardır ve imzası kaç bayttır?
2. @fig:pqcs-hypertree içinde, 1 katmanındaki 2 ağacının 3 yaprağı 0 katmanının hangi ağacını imzalar?
3. Bir FORS anahtarı neden birden çok kez kullanılabilir de bir Winternitz anahtarı kullanılamaz?
:::

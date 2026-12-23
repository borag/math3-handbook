---
title: "Bockstein dizisi"
source: content/A10-homological-algebra/02-long-exact-sequences/03-lexh-bockstein.md
source_hash: "e4ab0c4f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## n modülünde kohomoloji

$C$ burulmasız değişmeli grupların bir kompleksi ve $n \geq 1$ olsun. $n$ ile çarpma komplekslerin bir $C \to C$ morfizmasıdır ve monodur, çünkü hiçbir $C^i$'de $0$'dan başka, mertebesi $n$'yi bölen eleman yoktur. Demek ki
$$ 0 \to C \xrightarrow{\ n\ } C \to C/nC \to 0 $$ {#eq:lexh-n}
komplekslerin bir kısa tam dizisidir. Bir $M$ değişmeli grubunun *$n$-burulması* için ${}_nM = \{x \in M : nx = 0\}$ yazarız.

::: proposition prop:lexh-bockstein (Bockstein dizisi) {lean="none: the proof is long and is left to a later pass"}
$C$ burulmasız değişmeli grupların bir kompleksi ve $n \geq 1$ olsun.

1. Her $i$ için şu doğal kısa tam dizi vardır:
$$ 0 \to H^i(C)/nH^i(C) \to H^i(C/nC) \xrightarrow{\ \delta\ } {}_nH^{i+1}(C) \to 0 . $$ {#eq:lexh-bockstein}
$c \in C^i$, $dc = na$ eşitliğini sağlıyorsa $\delta$, $c$'nin sınıfını $a$'nın sınıfına gönderir.
2. $\beta\colon H^i(C/nC) \to H^{i+1}(C/nC)$, $\delta$ ve ardından $n$ modülünde indirgeme olsun. O zaman $\beta^2 = 0$'dır.
3. $\beta$, $0 \to C/nC \xrightarrow{n} C/n^2C \to C/nC \to 0$ kısa tam dizisinin bağlantı morfizmasıdır.
:::

::: proof
Madde 1 için @eq:lexh-n dizisinin uzun tam dizisini alın. $H^i$ toplamsal olduğundan, $n$'nin $H^i(C)$ üzerinde indüklediği morfizma $n$ ile çarpmadır. Koçekirdeği $H^i(C)/nH^i(C)$, $H^{i+1}(C)$ üzerindeki çekirdeği ise ${}_nH^{i+1}(C)$'dir. Aralarındaki üç terimdeki tamlık @eq:lexh-bockstein dizisini verir. Formül, $b = c$ kaldırmasıyla @prop:lexh-delta-formula önermesidir. Burulmasız grupların komplekslerinin bir $C \to D$ morfizması, @eq:lexh-n dizilerinin bir morfizmasını verir, dolayısıyla @prop:lexh-natural doğallığı verir.

Madde 2 için $\rho\colon H^i(C) \to H^i(C/nC)$, her derecede, indirgeme olsun. O zaman $\beta^2 = \rho\,(\delta\rho)\,\delta$'dır ve uzun dizi tam olduğundan $\delta\rho = 0$'dır.

Madde 3 için: $C$ burulmasız olduğundan $n$ ile çarpma, $C/nC$'den $C/n^2C$'ye iyi tanımlı ve monodur. $C \to C/nC$ ve $C \to C/n^2C$ indirgemeleri ile $C/nC$'nin birim morfizması, @eq:lexh-n dizisinden yeni diziye bir morfizma oluşturur. @prop:lexh-natural gereğince yeni bağlantı morfizması $\rho\delta = \beta$'dır.
:::

$\beta$ morfizmasına **Bockstein homomorfizması** (Bockstein homomorphism) denir. Madde 3 gereğince yalnızca $C/n^2C$ kompleksine ihtiyacı vardır.

## Açılış sorusu

Bir zincir kompleksi için @eq:lexh-bockstein dizisindeki burulma $H_{i-1}(C)$'ninkidir. $n = 2$ ve @eq:lexh-opening içindeki $\mathbb{Z}, \mathbb{Z}/2, 0$ homolojisini alın. $H_i/2H_i$ bölüm gruplarının boyutları $1, 1, 0$, aynı $i = 0, 1, 2$ derecelerindeki ${}_2H_{i-1}$ burulma gruplarının boyutları $0, 0, 1$'dir. Demek ki, homolojisi bu olan, burulmasız grupların her kompleksi için, $C/2C$'nin homolojisinin boyutları $1, 1, 1$'dir.

Genel olarak, $C$'nin kohomolojisi sonlu üreteçli olsun. $H^i(C)$'nin bir $\mathbb{Z}$ toplam terimi $H^i(C/nC)$'de $\mathbb{Z}/n$ verir. Bir $\mathbb{Z}/m$ toplam terimi iki derecede $\mathbb{Z}/\gcd(m, n)$ verir: bir bölüm grubu olarak $H^i(C/nC)$'de ve burulma olarak $H^{i-1}(C/nC)$'de. Bölüm 5, $C^i$'ler serbest olduğunda @eq:lexh-bockstein dizisinin parçalandığını gösterir, ama parçalanmanın doğal bir seçimi yoktur.

## Bockstein homomorfizması ne görür

::: example ex:lexh-four (Mertebesi dört olan bir sınıf)
$C$, $0$ ve $1$ derecelerinde $\mathbb{Z} \xrightarrow{4} \mathbb{Z}$ ve $n = 2$ olsun. O zaman $H^0(C) = 0$ ve $H^1(C) = \mathbb{Z}/4$'tür. $C/2C$ kompleksi $\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2$'dir, dolayısıyla @eq:lexh-bockstein ile uyumlu olarak $H^0(C/2C) = H^1(C/2C) = \mathbb{Z}/2$ olur.

$c = 1$, $C^0$'ın üreteci olsun. O zaman $dc = 4 = 2 \cdot 2$'dir, dolayısıyla $\delta[c]$, $2$'nin $\mathbb{Z}/4$'teki sınıfıdır. $0$ değildir. Ama $2$ modülünde indirgemesi $0$'dır, dolayısıyla $\beta = 0$ olur.
:::

$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ için aynı hesap $dc = 2 \cdot 1$ verir ve $\beta$ bir izomorfizmadır. @fig:lexh-bockstein ikisini karşılaştırır.

::: figure fig:lexh-bockstein {fig=a10-lexh-bockstein width=0.95}
Bir devirli grubun $2$ modülündeki iki izi. Solda: $H^1(C) = \mathbb{Z}/2$ için $\beta$ morfizması iki izi birleştirir. Sağda: $H^1(C) = \mathbb{Z}/4$ için alt derecedeki sınıf $\mathbb{Z}/4$'te, indirgemesi $0$ olan $2$'ye gider ve $\beta$ çifti görmez.
:::

Genel olarak, $p$ bir asal olsun ve $H^{i+1}(C)$ sonlu üreteçli olsun. $\beta$'nın $H^i(C/pC)$ üzerindeki rankı, $H^{i+1}(C)$'nin, mertebesi bir asal kuvveti ya da sonsuz olan devirli gruplara ayrılışındaki $\mathbb{Z}/p$ toplam terimlerinin sayısıdır. Bunun her $\mathbb{Z}/p^k$ toplam teriminde, katları farkıyla, mertebesi $p$ olan yalnız bir eleman, yani $p^{k-1}$, vardır ve onun $p$ modülünde indirgemesi ancak ve ancak $k = 1$ ise $0$'dan farklıdır. $k = 2$ olan toplam terimleri, $\beta$'nın kohomolojisi üzerinde ikinci bir işlem gerektirir (@exr:lexh-couple). Bölüm 8 bunu bir spektral diziye dönüştürür.

::: check chk:lexh-bockstein
1. Burulmasız grupların bir $C$ kompleksi için, $i = 3$ iken $H^i(C) = \mathbb{Z}/6$, öteki durumlarda $0$ olsun. $H^i(C/4C)$ gruplarının mertebelerini bulun.
2. @prop:lexh-bockstein neden $C^i$'lerin burulmasız olmasını gerektirir? Bunu $n = 2$ ile, $0$ derecesindeki $C = \mathbb{Z}/2$ üzerinde deneyin.
3. @ex:lexh-four örneğinde $n = 4$ için $\delta$ ve $\beta$ nedir?
:::

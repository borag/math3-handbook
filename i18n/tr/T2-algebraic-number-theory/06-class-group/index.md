---
title: "Sınıf grubunun sonluluğu"
source: content/T2-algebraic-number-theory/06-class-group/index.md
source_hash: "ae7c31ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tam sayılar halkası tek türlü çarpanlamadan ne kadar uzak olabilir? Bölüm 3 bu uzaklığı $\operatorname{Cl}(K)$ sınıf grubuyla ölçtü. Mertebesi ancak ve ancak $\mathcal{O}_K$'nin her ideali esas ise $1$'dir ve o zaman elemanlar tek bir biçimde çarpanlarına ayrılır. Bölüm 5 her idealde küçük bir eleman buldu. Bu bölüm iki sonucu birleştirir ve sınıf grubunun her zaman sonlu olduğunu gösterir. Mertebesi sınıf sayısıdır. @fig:fcls-opening, sınıf sayısını $\lvert d \rvert \leq 200$ olan $\mathbb{Q}(\sqrt d)$ kuadratik cisimleri için gösterir.

::: figure fig:fcls-opening {fig=t2-fcls-opening width=0.8}
$\lvert d \rvert \leq 200$ olan karesiz $d$'ler için $\mathbb{Q}(\sqrt d)$'nin $h$ sınıf sayısı. Eksenin altındaki çubuklar sanal cisimler, yani $d < 0$, üstündeki çubuklar ise gerçek cisimlerdir, yani $d > 0$. En büyük değer $d = -194$'te $h = 20$'dir. $d > 0$ için değerler yalnızca $1$, $2$, $3$ ve $4$'tür.
:::

İspat bir sınırdan fazlasını verir. Sınıf grubunu üreten sonlu bir asal idealler listesi verir ve normu küçük elemanlar bunlar arasındaki bağıntıları verir. Bu yöntemle sınıf gruplarını elle hesaplar ve yöntemi Smith normal biçimiyle bir algoritmaya dönüştürürüz. Sonra sonluluğu kullanırız. Sonluluk, birçok $d$ için $x^2 + d = y^3$ denklemlerini bir arada çözer. Sonlu sayıda asalı tersinir yaptıktan sonra ya da daha büyük bir cisme geçtikten sonra her ideali esas yapar. Hurwitz'e ait ikinci bir ispat hiç hacim kullanmaz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sayı cisminin sınıf grubunun sonlu olduğunu ispatlamak ve sınıflarını hangi ideallerin temsil ettiğini söylemek;
- küçük bir cismin sınıf grubunu, bağıntılarıyla ve hiçbir sınıfın gözden kaçmadığının bir ispatıyla birlikte, elle hesaplamak;
- bir bağıntı matrisi kurmak, bir grubu bu matrisin Smith normal biçiminden okumak ve bir bağıntı aramasının neyi ispatladığını söylemek;
- $3$, $\mathbb{Q}(\sqrt{-d})$'nin sınıf sayısını bölmediğinde $x^2 + d = y^3$ denklemini çözmek;
- sonlu sayıda asalı tersinir yaparak bir tam sayılar halkasını bir esas ideal bölgesine dönüştürmek;
- sonluluğu Hurwitz bölme lemmasıyla ikinci kez ispatlamak ve onun sınırını Minkowski sınırıyla karşılaştırmak.

## Ön koşullar

Bölüm 3'ten $\operatorname{Cl}(K)$ [[ideal-class-group|sınıf grubu]], bir [[norm-of-ideal|idealin normu]] ve bir [[hermite-normal-form-ideal|idealin Hermite normal biçimi]] gerekir. Bölüm 4'ten bir $p$ asal sayısı için $p\mathcal{O}_K$'nin çarpanlara ayrılması, Bölüm 5'ten ise @thm:geon-small-element ile birlikte @eq:geon-mk ile verilen $M_K$ [[minkowski-bound|Minkowski sınırı]] gerekir. A3'ten ya da A4'ten, elemanları tam sayı olan bir matrisin [[smith-normal-form|Smith normal biçimi]] gerekir (A3'ün Bölüm 8'i, A4'ün Bölüm 9'u). A7'nin Bölüm 10'undan [[dedekind-domain|Dedekind bölgeleri]], A7'nin Bölüm 2'sinden ise bir [[ring-localization|halkanın yerelleştirmesi]] gerekir.

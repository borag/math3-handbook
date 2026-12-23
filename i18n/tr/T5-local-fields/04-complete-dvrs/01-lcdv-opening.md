---
title: "Bir kuvvet bir düzey aşağı indirir"
source: content/T5-local-fields/04-complete-dvrs/01-lcdv-opening.md
source_hash: "fe0cd275"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}_5$'te $u = 6$ alın ve tekrar tekrar beşinci kuvvete yükseltin.

| $n$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- |
| $6^{5^n}$, $5^5$ modülünde | $6$ | $1526$ | $1376$ | $626$ |
| $v_5(6^{5^n} - 1)$ | $1$ | $2$ | $3$ | $4$ |

Bunun nedeni binom formülüdür. $n \geq 1$ ve $5$'e bölünmeyen bir $y \in \mathbb{Z}_5$ ile $u = 1 + 5^ny$ olsun. $u$'nun *düzeyi* $n$'dir diyoruz. O zaman şu geçerlidir:
$$ u^5 = 1 + 5 \cdot 5^ny + 10 \cdot 5^{2n}y^2 + 10 \cdot 5^{3n}y^3 + 5 \cdot 5^{4n}y^4 + 5^{5n}y^5 . $$ {#eq:lcdv-fifth-power}
Üçüncüden başlayarak bütün terimler $5^{n + 2}$'ye bölünür. Demek ki $u^5 \equiv 1 + 5^{n + 1}y \pmod{5^{n + 2}}$ olur. $u$ birimi $n$ düzeyinden $n + 1$ düzeyine geçer ve oradaki ilk basamağı eskisidir.

Aynı formül daha fazlasını söyler. $5$'in gittikçe yükselen kuvvetleri modülünde $1 + 5^ny \mapsto 5^ny$ dönüşümü, $5^{2n}$ büyüklüğünde bir hata farkıyla, çarpımları toplamlara dönüştürür. Hatasız bir dönüşüm istiyoruz ve analizin serisi adaydır:
$$ \log(1 + x) = x - \frac{x^2}2 + \frac{x^3}3 - \frac{x^4}4 + \cdots $$
$\mathbb{Q}_5$'te $x^n/n$ terimi $x^n$'den büyük olabilir, çünkü $n$'ye bölüyoruz. $5$'e, $25$'e ve böyle devam ederek bölmek basamak kaybettirir. $x^n$ bunu karşılayacak kadar küçük müdür?

::: example ex:lcdv-level-jump ($p = 2$ için düzensiz sıçramalar)
$\mathbb{Z}_2$'de $5 = 1 + 4$ biriminin düzeyi $2$, $5^2 - 1 = 24$'ün düzeyi $3$'tür. $3 = 1 + 2$ biriminin düzeyi $1$'dir, ama $3^2 - 1 = 8$'in düzeyi $3$'tür. $7 = 1 + 6$ için düzey $1$'den $4$'e gider, çünkü $7^2 - 1 = 48$'dir. $-1$'in düzeyi ise $1$'dir, oysa $(-1)^2 - 1 = 0$ her düzeydedir. Demek ki düzeyleri aynı olan iki birimin karelerinin düzeyleri farklı olabilir. Bunun en çok bir düzey için, burada $1$ düzeyi için, olduğunu göreceğiz.
:::

Bütün $1 + 2\mathbb{Z}_2$ grubu üzerinde çarpımları toplamlara dönüştüren bir logaritma varsa $2\log(-1) = \log 1 = 0$'dır. Demek ki bu logaritma birebir olamaz. $K$'deki birim kökler logaritma için bir engeldir ve onları bilmemiz gerekir.

## Laurent serileri için aynı soru

$\mathbb{F}_5((t))$'de $u = 1 + t^n$ alın. Şimdi $u^5 = 1 + t^{5n}$'dir, çünkü ortadaki binom katsayıları $0$'dır. Düzey $1$ yükselmez, $5$ ile çarpılır. $\mathbb{Q}_5$ ve $\mathbb{F}_5((t))$ cisimleri ağaç olarak birbirine benzer, ama birim grupları izomorf değildir. $\mathbb{Q}_5$'te düzeyi $2$ olan her birim, düzeyi $1$ olan bir birimin beşinci kuvvetidir. $\mathbb{F}_5((t))$'de düzeyi $2$ olan hiçbir birim bir beşinci kuvvet değildir.

## Çarpımları koruyan basamaklar

Şimdi $1$'e yakın olmayan bir birim alın ve tekrar tekrar beşinci kuvvete yükseltin. $5^5 = 3125$ modülünde $2$'den başlayan dizi şudur:
$$ 2 , \quad 2^5 = 32 , \quad 2^{25} \equiv 1307 , \quad 2^{125} \equiv 1432 , \quad 2^{625} \equiv 2057 , \quad 2^{3125} \equiv 2057 . $$ {#eq:lcdv-powers-of-two}
Dizi sabitleşir. $\mathbb{Z}_5$'teki limit, $\zeta^5 = \zeta$ ve $\zeta \equiv 2 \pmod 5$ olan bir $\zeta$ sayısıdır, dolayısıyla $\zeta$ bir dördüncü birim köktür. $2$'nin sınıfında, hiçbir seçim yapmadan, mertebesi $4$ olan bir eleman bulduk. $1, 2, 3, 4$'ten başlayan dört limit bir grup oluşturur ve bu grup $\mathbb{F}_5^\times$'in $\mathbb{Z}_5^\times$ içindeki bir kopyasıdır.

Demek ki $\mathbb{Q}_5^\times$ grubunun üç parçası vardır: $5$'in kuvvetleri, dört birim kök ve $1$'e yakın birimler. İlk ikisi kolaydır. Bölümün geri kalanı bunu her yerel cisim için kesinleştirir ve üçüncü parçayı belirler.

::: check chk:lcdv-opening
1. $v_7(8^{49} - 1)$ kaçtır?
2. $\mathbb{F}_5((t))$'de $(1 + t^2)^{25}$'in düzeyi nedir ve $\mathbb{Q}_5$'te $26^{25}$'in düzeyi nedir?
3. Tek sayı olan her $u$ tam sayısı için neden $v_2(u^2 - 1) \geq 3$'tür?
:::

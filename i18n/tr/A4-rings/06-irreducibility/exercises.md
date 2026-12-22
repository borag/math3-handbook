---
title: Alıştırmalar
source: content/A4-rings/06-irreducibility/exercises.md
source_hash: "e7a066aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:irrt-cubic {level=1}
$f = x^3 - 2x + 7$ olsun.

1. Rasyonel kök adaylarını listeleyin ve hiçbirinin kök olmadığını gösterin. $f$'nin $\mathbb{Q}$ üzerinde indirgenemez olduğu sonucuna varın.
2. $f$'nin indirgenemez olduğunu bu kez $5$ modülünde indirgeyerek yeniden gösterin.
3. $f$'nin $2$ modülünde ve $3$ modülünde bir kökü olduğunu gösterin, yani bu asallar işe yaramaz.
:::

::: exercise exr:irrt-eisenstein-check {level=1}
$3x^5 + 15x + 10$ polinomunun 5 asalında bir Eisenstein polinomu olduğunu gösterin. Neden 2 ya da 3 asalında Eisenstein polinomu olmadığını açıklayın. Bu polinom $\mathbb{Z}[x]$ içinde indirgenemez mi?
:::

::: exercise exr:irrt-f2-quartic {level=1}
$\mathbb{F}_2$ üzerinde:

1. $x^4 + x + 1$ polinomunun indirgenemez olduğunu gösterin;
2. $x^4 + x^2 + 1$ polinomunu çarpanlarına ayırın;
3. $x^4 + x^3 + x + 1$ polinomunu çarpanlarına ayırın.
:::

::: exercise exr:irrt-x4-plus-1-q {level=2}
$x^4 + 1$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu Eisenstein ölçütünü kullanmadan ispatlayın. Rasyonel kökü olmadığını gösterin. Sonra $x^4 + 1 = (x^2 + ax + b)(x^2 + cx + d)$ olduğunu ve $a, b, c, d$'nin tam sayı olduğunu varsayın, katsayıları karşılaştırın ve bir çelişkiye ulaşın. Tam sayı katsayıları neden varsayabilirsiniz?
:::

::: exercise exr:irrt-artin-schreier-root {level=2}
$p$ bir asal ve $a \in \mathbb{F}_p$, $a \neq 0$ olsun. $x^p - x - a$ polinomunun $\mathbb{F}_p$ içinde kökü olmadığını gösterin. $x^2 + x + 1$ polinomunun $\mathbb{F}_2$ üzerinde, $x^3 - x - 1$ polinomunun $\mathbb{F}_3$ üzerinde indirgenemez olduğu sonucuna varın.
:::

::: exercise exr:irrt-cubics-f3 {level=2}
$\mathbb{F}_3$ üzerindeki monik indirgenemez üçüncü dereceden polinomları kök arayarak listeleyin. Bunların $N_3(3) = 8$ tane olduğunu kontrol edin. @prop:irrt-frobenius-product gereğince bunların çarpımı $(x^{27} - x)/(x^3 - x)$ olur. Derecelerin uyuştuğunu kontrol edin.
:::

::: exercise exr:irrt-quintic {level=2 compute=true}
$f = x^5 - 5x + 12$ olsun.

1. $f$'nin rasyonel kökü olmadığını gösterin.
2. $f$'nin hiçbir asalda Eisenstein polinomu olmadığını gösterin.
3. $f$'yi $3$ modülünde indirgeyin ve sonucu çarpanlarına ayırın. 3 asalının neden indirgenemezliği ispatlamadığını açıklayın.
4. Paketin `FactorDegrees` fonksiyonunu kullanarak $f$'nin $7$ modülünde indirgenemez olduğunu gösterin ve $f$'nin $\mathbb{Q}$ üzerinde indirgenemez olduğu sonucuna varın.
:::

::: exercise exr:irrt-phi9 {level=2}
$\Phi_9(x) = x^6 + x^3 + 1 = \Phi_3(x^3)$ olsun.

1. $\Phi_9(x + 1)$ polinomunu hesaplayın ve 3 asalında bir Eisenstein polinomu olduğunu gösterin.
2. Her $p$ asalı ve $k \geq 1$ için $\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$ olduğunu ve $p$ modülünde $\Phi_{p^k}(x + 1) \equiv x^{\varphi(p^k)}$ olduğunu gösterin.
3. $\Phi_{p^k}(1) = p$ olduğunu gösterin ve $\Phi_{p^k}$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğu sonucuna varın.
:::

::: exercise exr:irrt-non-monic-mod-p {level=2}
1. $5x^3 + 8x^2 + 3x + 15$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu $2$ modülünde indirgeyerek gösterin.
2. $3x^2 + 7x + 2$ polinomu indirgenebilirdir. Onu çarpanlarına ayırın, $3$ modülünde indirgeyin ve @thm:irrt-mod-p teoreminin neden uygulanamadığını açıklayın.
3. $f$ ilkel olsun ve $p$ asalının $f$'nin baş katsayısını böldüğünü, $\overline{f}$ polinomunun da $\deg f - 1$ dereceli indirgenemez olduğunu varsayın. $f$'nin indirgenemez olduğunu ya da 1 dereceli bir çarpanı olduğunu gösterin.
:::

::: exercise exr:irrt-degree-patterns {level=2}
$\mathbb{Z}[x]$ içinde 7 dereceli monik bir $f$ polinomunun çarpan dereceleri $2$ modülünde $3, 4$, $3$ modülünde $1, 6$, $5$ modülünde $1, 2, 4$'tür.

1. $f$'nin indirgenemez olduğunu gösterin.
2. Yalnızca $2$ ve $5$ modülündeki verileri biliyorsanız, $f$'nin bir çarpanı hangi derecelere sahip olabilir?
3. 4 dereceli monik bir polinom için, birlikte indirgenemezliği ispatlayan ama tek başına hiçbiri ispatlamayan iki asal modülünde çarpan dereceleri verin.
:::

::: exercise exr:irrt-eisenstein-domain {level=3}
$R$, kesirler cismi $K$ olan bir UFD olsun ve $\pi$, $R$'nin bir asal elemanı olsun.

1. $R[x]$ içindeki $f = a_n x^n + \dots + a_0$ için Eisenstein ölçütünü $\pi$ asal elemanında ifade edin ve ispatlayın. $\mathbb{F}_p$ yerine $R/(\pi)$ bölgesini kullanın.
2. $F$ bir cisim olsun. Her $n \geq 1$ için $x^n - y$ polinomunun $F[x, y] = (F[y])[x]$ içinde indirgenemez olduğunu gösterin.
3. $x^2 + y^2 - 1$ polinomunun $\mathbb{Q}[x, y]$ içinde indirgenemez olduğunu gösterin. $\mathbb{Q}[y]$'nin $y - 1$ asal elemanını kullanın.
:::

::: exercise exr:irrt-count-formula {level=3}
Möbius fonksiyonu şöyledir: $\mu(1) = 1$, $d$ birbirinden farklı $k$ asalın çarpımı ise $\mu(d) = (-1)^k$, diğer durumlarda $\mu(d) = 0$. Möbius ters çevirme formülü şunu söyler: her $n \geq 1$ için $g(n) = \sum_{d \mid n} h(d)$ ise $h(n) = \sum_{d \mid n} \mu(d) g(n/d)$.

1. $N_p(n) = \frac{1}{n} \sum_{d \mid n} \mu(d) p^{n/d}$ olduğunu ispatlayın.
2. Formülle $N_2(12)$ ve $N_3(6)$ değerlerini hesaplayın.
3. Her $p$ asalı için $\sum_{d \mid n} \mu(d) p^{n/d}$ toplamının $n$'ye bölündüğü sonucuna varın. Bu, $n$ bir asal olduğunda ne söyler?
:::

::: exercise exr:irrt-biquadratic {level=3}
$f = x^4 - 10x^2 + 1$ olsun. Bu, kökü $\sqrt 2 + \sqrt 3$ olan polinomdur.

1. $f$'nin $\mathbb{Q}$ üzerinde indirgenemez olduğunu gösterin. Önce rasyonel kökleri, sonra $\mathbb{Z}$ üzerinde $(x^2 + ax + b)(x^2 + cx + d)$ çarpanlarını dışlayın.
2. $f = (x^2 - 1)^2 - 8x^2 = (x^2 + 1)^2 - 12x^2 = (x^2 - 5)^2 - 24$ olduğunu gösterin.
3. $f$'nin her asal modülünde indirgenebilir olduğunu ispatlayın. $2$, $3$ ve $6$ sayıları için @lem:irrt-squares lemmasını kullanın.
:::

::: exercise exr:irrt-artin-schreier {level=3}
$p$ bir asal, $\mathbb{F}_p$ içinde $a \neq 0$ ve $f = x^p - x - a$ olsun.

1. $\alpha$, $\mathbb{F}_p$'yi içeren bir $K$ cisminde $f$'nin bir kökü olsun (@cor:rquo-root-exists). Her $c \in \mathbb{F}_p$ için $\alpha + c$'nin de bir kök olduğunu ve $K[x]$ içinde $f = \prod_{c \in \mathbb{F}_p} (x - \alpha - c)$ olduğunu gösterin.
2. $\mathbb{F}_p[x]$ içinde $f = gh$ olsun; burada $g$, $1 \leq k < p$ olmak üzere $k$ dereceli monik bir polinomdur. $g$'de $x^{k-1}$'in katsayısına bakın ve $\alpha \in \mathbb{F}_p$ olduğunu gösterin.
3. @exr:irrt-artin-schreier-root ile $f$'nin $\mathbb{F}_p$ üzerinde indirgenemez olduğu sonucuna varın. Yani $x^5 - x - 1$ polinomu $5$ modülünde indirgenemezdir.
:::

::: exercise exr:irrt-schonemann {level=4 source=schonemann1846}
Schönemann ölçütü Eisenstein'dan dört yıl önce, asal kuvvetleri modülünde denklikler üzerine bir çalışmada buldu.

1. $f \in \mathbb{Z}[x]$, $n$ dereceli monik olsun ve $f = (x - a)^n + pF$ olsun; burada $\deg F < n$ ve $p \nmid F(a)$. $f(x + a)$ polinomunun $p$ asalında bir Eisenstein polinomu olduğunu gösterin. Tersine, her monik Eisenstein polinomunun $a = 0$ ile bu biçimde olduğunu gösterin.
2. Schönemann'ın genel biçimini ispatlayın. $f \in \mathbb{Z}[x]$ monik olsun ve $\varphi \in \mathbb{Z}[x]$ monik olsun; $\overline{\varphi}$, $p$ modülünde indirgenemez olsun. $f = \varphi^n + pF$ olsun ve $\overline{\varphi}$, $\overline{F}$'yi bölmesin. O zaman $f$, $\mathbb{Q}$ üzerinde indirgenemezdir. Bir çarpanı $g = \varphi^s + pG$ biçiminde yazın.
3. 2\. maddeyi $p = 3$ ile $f = (x^2 + 1)^2 + 3x$ polinomuna uygulayın.
:::

::: exercise exr:irrt-lemniscate {level=4 source=eisenstein1850}
Eisenstein ölçütünü yalnızca $\mathbb{Z}$ için değil, Gauss tam sayıları $\mathbb{Z}[i]$ için de ifade etti, çünkü lemniskatı eşit yaylara bölen denklemler için buna ihtiyacı vardı. @exr:irrt-eisenstein-domain alıştırmasının sonucunu ve $\mathbb{Z}[i]$'nin bir UFD olduğunu (Bölüm 4) kullanın.

1. Her $n \geq 1$ için $x^n - (2 + i)$ polinomunun $\mathbb{Q}(i)$ üzerinde indirgenemez olduğunu gösterin.
2. $x^4 + 1$ polinomunun $\mathbb{Z}[i]$ üzerinde indirgenebilir olduğunu gösterin. Sonra $x^4 + 4x^3 + 6x^2 + 4x + 2$ kaydırılmış polinomunun $\mathbb{Z}$ üzerinde $2$ asalında bir Eisenstein polinomu olduğu hâlde, $1 + i$ Gauss asalında bir Eisenstein polinomu olmadığını kontrol edin.
3. $x^2 - 3$ polinomunun $\mathbb{Q}(i)$ üzerinde indirgenemez olduğunu, bir Gauss asalında Eisenstein argümanıyla gösterin.
:::

::: exercise exr:irrt-count-compute {level=2 compute=true}
1. `CountIrreducible` ve `GaussCount` fonksiyonlarını kullanarak $n \leq 16$ için $N_2(n)$ ve $n \leq 9$ için $N_3(n)$ değerlerini hesaplayın. İki fonksiyon uyuşuyor mu?
2. Her durumda $n N_p(n) / p^n$ değerini hesaplayın ve @cor:irrt-exists sonucundaki sınırlarla karşılaştırın.
3. `CountIrreducible` fonksiyonunun çalışma süresi $n$ ile nasıl artıyor? $N_2(24)$ için süreyi tahmin edin.
:::

## Konuşalım

- $p$ modülünde indirgeme, sonsuz $\mathbb{Z}[x]$ halkası hakkındaki bir soruyu sonlu bir soruya dönüştürür. $\mathbb{Z}$ üzerindeki bir problemin asallar modülünde çalışarak çözüldüğü başka yerler üzerine bir arkadaşınızla konuşun.
- Eisenstein ölçütü bir hileye benzer. İndirgemeyle yapılan ispattan sonra, bir arkadaşınıza ölçütün neden doğal olduğunu ve @fig:irrt-eisenstein-newton içindeki resmin bu konuda ne söylediğini açıklayın.
- $x^4 + 1$ polinomu her asal modülünde çarpanlarına ayrılır ama $\mathbb{Q}$ üzerinde ayrılmaz. Bunun asallar modülünde hesaplamanın sınırları hakkında ne söylediğini ve Zassenhaus çarpanlara ayırma algoritmasının bununla nasıl başa çıktığını tartışın.
- Küçük bir proje: $x^5 - x - 1$, $x^5 - 5x + 12$ ve $x^4 + 1$ polinomlarının çarpan derecelerini 1000'e kadar olan asallar modülünde hesaplayın ve her örüntünün kaç kez görüldüğünü sayın. Sıklıklarda bir kural arayın.

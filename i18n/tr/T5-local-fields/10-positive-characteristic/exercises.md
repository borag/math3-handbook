---
title: "Alıştırmalar"
source: content/T5-local-fields/10-positive-characteristic/exercises.md
source_hash: "75004aec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lpos-reduce {level=1}
$\mathbb{F}_2((t))$ üzerinde $t^{-4} + t^{-2} + t$'nin indirgenmiş biçimini bulun. Sonra $y^2 + y = t^{-4} + t^{-2} + t$'nin bu cisimdeki bütün çözümlerini bulun.
:::

::: exercise exr:lpos-splitting {level=1}
$\mathbb{F}_5(t)$'nin derecesi $1$ olan hangi yerleri $\sqrt{t^2 + 2}$ ile genişlemede parçalanır, hangileri atıldır ya da dallanır? Cevaptan $L(u, t^2 + 2)$'yi hesaplayın.
:::

::: exercise exr:lpos-symbol {level=1}
$\mathbb{F}_3$ üzerinde $\left(\frac{t^2 + 1}{t^2 + t + 2}\right)$'yi iki yolla hesaplayın: @cor:lpos-jacobi ile ve dokuz elemanlı cisimde bir hesapla.
:::

::: exercise exr:lpos-ct2 {level=1}
Her $q$ için $C_{t^2}(x)$ ve $C_{t^3}(x)$'i hesaplayın. $q = 2$ için $C_{t^3 + t + 1}(x)$'i bulun ve içteki katsayıların $t^3 + t + 1$'e bölündüğünü kontrol edin.
:::

::: exercise exr:lpos-count {level=2}
$K = \mathbb{F}_2((t))$ ve $m \geq 1$ olsun.

1. $K$'nin $\bar K$'deki, derecesi $2$ olan kaç ayrılabilir genişlemesi dallanmamıştır ya da sıçraması en çok $m$'dir?
2. Kaçının sıçraması tam olarak $m$'dir?
3. $n = 2$ için Serre kütle formülünü (@thm:lunr-mass) kontrol edin. Burada toplamın sonsuz sayıda terimi vardır.
:::

::: exercise exr:lpos-two-types {level=2}
$K = \mathbb{F}_p((t))$ olsun ve $\Pi$, $x^p - t$'nin, $y$ ise $x^p - x - t^{-1}$'in bir kökü olsun. $K(\Pi)$ ve $K(y)$'nin tam dallandığını ve derecelerinin $p$ olduğunu gösterin. Her biri için $K$ üzerindeki otomorfizmaların sayısını, izin görüntüsünü ve $t$'yi bir yerel üretecin fonksiyonu olarak veren bir kuvvet serisini bulun. İki cisim izomorf mudur? $K$ üzerinde izomorf mudur?
:::

::: exercise exr:lpos-minus-one {level=2}
Bir $K$ yerel cismi için $s$, $K$'de toplamı $-1$ olan karelerin en küçük sayısı olsun. Şu durumlarda $s$'yi bulun.

1. $K$'nin karakteristiği $2$'dir.
2. $K$'nin kalan sınıfı cisminin $q$ elemanı vardır ve $q$ tek sayıdır.
3. $K = \mathbb{Q}_2$. İpucu: $x^2 + y^2 + z^2 + w^2$'nin $8$ modülünde bir ilkel sıfırı var mıdır?
4. $K = \mathbb{Q}_2(\zeta_3)$.
:::

::: exercise exr:lpos-l-small {level=2}
$q$ tek sayı olsun ve $g \in \mathbb{F}_q[t]$, başkatsayısı $c$ olan karesiz bir polinom olsun. $L(u, g)$'yi derecesi $1$ olan bütün $g$'ler ve derecesi $2$ olan bütün $g$'ler için hesaplayın. $g$'nin derecesi $2$ ise $y^2 = g(x)$'in $\mathbb{F}_q^2$'de kaç çözümü vardır?
:::

::: exercise exr:lpos-carlitz-infinity {level=2}
$P = t$ ve $\Lambda_P$'de $\lambda \neq 0$ olsun. $F(\lambda)$'yı bir kökle genişleme olarak bulun. $t$'de ve $\infty$'da tam dallandığını ve $\infty$'daki dallanmanın uysal olduğunu gösterin. $\mathbb{Q}(\zeta_p)$ için $\mathbb{Q}$'nun gerçek yerinde hangi grubu elde ederiz?
:::

::: exercise exr:lpos-warning {level=2}
1. $\mathbb{F}_{q^d}$'nin $\mathbb{F}_q$ üzerindeki bir $\omega_1, \dots, \omega_d$ tabanı için $N(x_1, \dots, x_d)$, $x_1\omega_1 + \dots + x_d\omega_d$'nin normu olsun. $N$'nin, $\mathbb{F}_q^d$'de yalnızca aşikâr sıfırı olan, derecesi $d$ olan bir form olduğunu gösterin.
2. $c \in \mathbb{F}_q^\times$ olsun. $N(x) - c$'nin $\mathbb{F}_q^d$'de kaç sıfırı vardır? Bu sayı $p$'ye bölünür mü?
3. Verilen $d_1, \dots, d_m$ dereceleri için, $d_1 + \dots + d_m$ değişkenli ve yalnızca aşikâr ortak sıfırı olan formlar bulun.
:::

::: exercise exr:lpos-frobenius {level=3}
$P$ ve $Q$ farklı monik indirgenemez polinomlar, $M = F(\Lambda_P)$ ve $w$, $M$'nin, $Q$'nun üstünde, kalan sınıfı cismi $\ell$ olan bir yeri olsun.

1. $\Lambda_P$'nin farklı elemanlarının $\ell$'deki sınıflarının farklı olduğunu gösterin.
2. $M/F$'nin, $w$'yi kendisine götüren ve $\ell$ üzerinde $x \mapsto x^{\lvert Q \rvert}$ veren bir $\varphi$ otomorfizması vardır. $\varphi = \sigma_Q$, yani $\varphi(\lambda) = C_Q(\lambda)$ olduğunu gösterin.
3. $w$'nin $f$ kalan sınıfı derecesinin, $Q$'nun $(A/P)^\times$'taki mertebesi olduğunu gösterin. Hangi $Q$'lar için $Q$'nun üstündeki bütün yerlerde $f = 1$'dir?
:::

::: exercise exr:lpos-reciprocity-again {level=3}
$q$ tek sayı, $P$ ve $Q$ farklı monik indirgenemez polinomlar, $d = \deg P$ ve $0 \neq \lambda \in \Lambda_P$ olsun. $w$, $\deg b < d$ olan bütün monik $b \in A$ üzerinden $C_b(\lambda)$'ların çarpımı olsun.

1. $w^{q - 1} = (-1)^dP$ olduğunu gösterin. Demek ki $M = F(\Lambda_P)$, $P^* = (-1)^dP$'nin bir karekökünü içerir.
2. $P$'ye bölünmeyen her $b \in A$ için $\sigma_b(\sqrt{P^*}) = \left(\frac bP\right)\sqrt{P^*}$ olduğunu gösterin. İpucu: mertebesi çift sayı olan devirli bir grubun, $\{\pm1\}$'in üzerine yalnız bir homomorfizması vardır.
3. $\left(\frac QP\right) = \left(\frac{P^*}Q\right)$ olduğunu göstermek için @exr:lpos-frobenius alıştırmasını kullanın ve @thm:lpos-reciprocity teoremini türetin.
:::

::: exercise exr:lpos-power-classes {level=3}
$K = \mathbb{F}_q((t))$ olsun.

1. $K^\times/K^{\times p}$ grubunun sonsuz olduğunu gösterin. İpucu: $p \nmid m$ ile $1 + t^m$'yi göz önüne alın.
2. $L$ ve $M$, $K$'nin derecesi $p$ olan, farklı $m \geq 1$ ve $n \geq 1$ sıçramalarına sahip devirli genişlemeleri olsun. $N_{L/K}(L^\times) \neq N_{M/K}(M^\times)$ olduğunu gösterin.
3. $K^\times$'ta indeksi $p$ olan sonsuz sayıda alt grubun norm grubu olduğu sonucuna varın. $\mathbb{Q}_p^\times$'ın indeksi $p$ olan kaç alt grubu vardır?
:::

::: exercise exr:lpos-global-lang {level=3}
1. $F = \mathbb{F}_q(t)$'nin bir $C_2$ cismi olduğunu gösterin. İpucu: @thm:lpos-lang teoreminin ispatındaki gibi derecesi en çok $N$ olan polinomlar alın. Form artık büyük $N$ için aşikâr olmayan kesin bir sıfıra sahiptir.
2. @thm:lpos-lang teoremini 1. maddeden, katsayıların yaklaştırmalarıyla ve @prop:lhen-compactness ile türetin.
3. $\mathbb{F}_3(t)$ üzerinde yalnızca aşikâr sıfırı olan, dört değişkenli ve derecesi $2$ olan bir form verin.
:::

::: exercise exr:lpos-nine {level=3}
1. $L$, $\mathcal{O}_L$'nin tabanı $1, \theta, \theta^2$ olmak üzere, $\mathbb{Q}_p$'nin derecesi $3$ olan dallanmamış genişlemesi olsun. $N(x_1, x_2, x_3)$, $x_1 + x_2\theta + x_3\theta^2$'nin normu olsun. $N$'den, $\mathbb{Q}_p$'de yalnızca aşikâr sıfırı olan, dokuz değişkenli kübik bir form kurun.
2. $p = 2$ ve $x^3 + x + 1$'in bir $\theta$ kökü için $N$'yi hesaplayın.
3. 1\. maddeyi, herhangi bir yerel cisim üzerinde $d^2$ değişkenli, derecesi $d$ olan bir forma genelleştirin.
:::

::: exercise exr:lpos-weil-cubic {level=4 source=rosen2002}
$q$ tek sayı olsun ve $g \in \mathbb{F}_q[t]$ monik, karesiz ve derecesi $3$ olsun. $\alpha, \beta \in \mathbb{C}$ ile $L(u, g) = 1 + a_1u + a_2u^2 = (1 - \alpha u)(1 - \beta u)$ yazıyoruz.

1. $a_1$'in, $x \in \mathbb{F}_q$ üzerinden $\chi(g(x))$'lerin toplamı olduğunu gösterin.
2. $e : \mathbb{F}_q \to \mathbb{C}^\times$, toplamsal grubun aşikâr olmayan bir homomorfizması olsun. $b \in A$ için $c_2(b)$, $b$'nin $g$ modülündeki kalanında $t^2$'nin katsayısı olsun. $\left(\frac bg\right)e(c_2(b))$'nin $g$ modülündeki bütün $b$ sınıfları üzerinden $G$ toplamını göz önüne alın. $\lvert G \rvert = q^{3/2}$ ve $\lvert G \rvert = \sqrt q\,\lvert a_2 \rvert$ olduğunu gösterin. Demek ki $\lvert \alpha\beta \rvert = q$'dur.
3. $k \geq 1$ olsun. $\mathbb{F}_{q^k}$ üzerinde bir polinom olarak $g$'nin L-fonksiyonunun $(1 - \alpha^ku)(1 - \beta^ku)$ olduğunu gösterin.
4. Öyle bir $C$ sabiti olduğunu varsayın ki her $k \geq 1$ için, $\mathbb{F}_{q^k}$'de $y^2 = g(x)$ olan $(x, y)$ ikililerinin sayısı $q^k$'den en çok $Cq^{k/2}$ kadar farklı olsun. $\lvert \alpha \rvert = \lvert \beta \rvert = \sqrt q$ olduğunu ve $C = 2$ alınabileceğini gösterin.
:::

::: exercise exr:lpos-compute-l {level=2 compute=true}
1. $\mathbb{F}_7$ üzerinde derecesi $3$ olan bütün monik karesiz $g$'ler için $L(u, g)$'yi hesaplayın. Her $a_1$ kaç kez ortaya çıkar? Weil sınırına ulaşılır mı?
2. Aynısını $\mathbb{F}_3$ üzerinde derece $5$ için yapın. $a_1, a_2, a_3, a_4$ katsayıları arasında hangi bağıntılar geçerlidir? Bunlar sıfırlar için ne demektir?
:::

::: exercise exr:lpos-lean {level=2 lean=true}
Sonlu bir cisim üzerinde $d$'den çok değişkenli, derecesi $d \geq 1$ olan bir formun aşikâr olmayan bir sıfırı olduğunu Lean'de ispatlayın. Mathlib'de Chevalley ve Warning'in teoremi `char_dvd_card_solutions` adıyla vardır.
:::

::: lean exr:lpos-lean
:::

## Konuşalım

1. *Hangi sütun modeldir?* Birçok teorem önce sayılar için, sonra polinomlar için bulundu, bazıları ise ters sırayla. Karşılıklılık yasasını, Riemann hipotezini ve Artin'in sanısını alın. İlk ispat hangi sütundaydı ve öteki sütun ondan ne öğrendi?
2. *İspat olarak saymak.* Lang teoreminin ispatı bilinmeyenleri ve denklemleri sayar. Bu derste böyle bir ispatı daha önce nerede gördünüz? Böyle bir ispat neyi gösterebilir, neyi hiçbir zaman gösteremez?
3. *Tek bir yanlış asal.* Artin'in sanısı $d = 4$ ve $p = 2$ için geçersizdir ve sonlu sayıda $p$ dışında bütün $p$'ler için geçerlidir. O zaman sanı yanlış mıdır, yoksa hemen hemen doğru mudur? Bugün onu nasıl ifade ederdiniz?
4. *Öğretin.* Yalnızca $4$ modülündeki ve $16$ modülündeki kalanları bilen birine, Terjanian'ın formunun neden aşikâr olmayan sıfırı olmadığını beş dakikada açıklayın.
5. *Küçük bir proje.* Katsayıları küçük olan, $\mathbb{F}_3[t]$ üzerinde dört değişkenli bir kuadratik formun derecesi küçük, aşikâr olmayan bir sıfırı olup olmadığına karar veren bir program yazın. Rastgele formlar alın ve sıfırı olan formların oranının, izin verdiğiniz dereceye nasıl bağlı olduğunu çizin.

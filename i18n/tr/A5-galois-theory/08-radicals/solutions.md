---
title: Çözümler
source: content/A5-galois-theory/08-radicals/solutions.md
source_hash: "04210d12"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kumm-radicals
1. Burada $p = 6$ ve $q = -20$ olduğundan $q^2/4 + p^3/27 = 100 + 8 = 108$ ve $d = \sqrt{108} = 6\sqrt 3$ olur. $(1 + \sqrt 3)^3 = 1 + 3\sqrt 3 + 9 + 3\sqrt 3 = 10 + 6\sqrt 3$ olduğundan $u = 1 + \sqrt 3$ alabiliriz. O zaman $v = -2/(1 + \sqrt 3) = 1 - \sqrt 3$ olur ve ilk kök $u + v = 2$ olur. Öbür ikisi $\omega u + \omega^2 v = (\omega + \omega^2) + \sqrt 3(\omega - \omega^2) = -1 + 3i$ ve onun eşleniği $-1 - 3i$ olur. Gerçekten $x^3 + 6x - 20 = (x - 2)(x^2 + 2x + 10)$ eşitliği sağlanır.
2. $\mathbb{Q} \subseteq \mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}(\sqrt 2, \sqrt 5) \subseteq \mathbb{Q}(\sqrt 2, \sqrt 5, \gamma)$ kulesini alın; burada $\gamma = \sqrt[3]{1 + \sqrt 5}$ olsun. $\gamma^3 = 1 + \sqrt 5$ ikinci cismin içinde olduğundan üsler 2, 2 ve 3'tür. En üstteki cisim $\sqrt 2 + \gamma$ elemanını içerir.
3. Bu cisim, üsleri 2 ve 2 olan $\mathbb{Q} \subseteq \mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}(\sqrt 2, \sqrt 3)$ kulesiyle kök genişlemesidir. $(x^2 - 2)(x^2 - 3)$ polinomunun parçalanma cismi olduğundan normaldir.
:::

::: answer chk:kumm-pure
1. $x^3 - 5$ polinomu $\mathbb{Q}(\omega)$ üzerinde indirgenemezdir: orada bir kök olsaydı $\mathbb{Q}$ üzerinde derecesi en çok 2 olurdu, oysa $\sqrt[3]{5}$ elemanının derecesi 3'tür. Dolayısıyla grup, $\sqrt[3]{5} \mapsto \omega\sqrt[3]{5}$ ile üretilen 3. mertebeden devirli gruptur. $x^3 - 8$ polinomunun kökleri $2$, $2\omega$ ve $2\omega^2$ olup hepsi $\mathbb{Q}(\omega)$ içindedir. Bu yüzden $d = 1$ olur ve grup aşikârdır.
2. $(1 + i)^2 = 2i$ olduğundan $(1 + i)^4 = -4$ bulunur. Yani $\alpha = 1 + i$, $x^4 + 4$ polinomunun köküdür. $\alpha$ elemanı $\mathbb{Q}(i)$ içinde olduğundan $d = 1$ ve $\alpha^1 \in \mathbb{Q}(i)$ olur. Dört kök $\pm 1 \pm i$ sayılarıdır.
3. $f(k) = 2k + 1$ ve $g(k) = 3k$ olsun. $\mathbb{Z}/5$ içinde $f(g(k)) = 6k + 1 = k + 1$ ve $g(f(k)) = 6k + 3 = k + 3$ olur. İki bileşke farklıdır, dolayısıyla $F_{20}$ değişmeli değildir. İkisi de ötelemedir; bu, $F_{20}/T$ bölüm grubunun değişmeli olmasıyla uyumludur.
:::

::: answer chk:kumm-cyclic
1. Burada $n = 2$, $\zeta = -1$ ve $\sigma$, $\sqrt 2$ elemanını sabit bırakır. Yani $(-1, \sqrt 2 + \sqrt 3) = (\sqrt 2 + \sqrt 3) - (\sqrt 2 - \sqrt 3) = 2\sqrt 3$ olur ve karesi $12 \in K$ olur. Böylece $L = K(\sqrt{12})$ bulunur.
2. $(1, \theta) = \theta + \sigma(\theta) + \dots + \sigma^{n-1}(\theta) = \operatorname{Tr}_{L/K}(\theta)$ olur ve bu $K$ içindedir. Yalnızca $K$'yı üretir. @thm:kumm-cyclic ispatında $\zeta$ ilkel olmalıdır; böylece $\sigma$ rezolventi yerinden oynatır.
3. @def:kumm-resolvent tanımından sonraki hesaba göre $\sigma(r_1) = \omega^{-1}r_1 = \omega^2 r_1$ ve $\sigma(r_2) = \omega^{-2}r_2 = \omega r_2$ olur. Doğrudan hesapla, $\sigma(r_1) = a_2 + \omega a_4 + \omega^2 a_1 = \omega^2(a_1 + \omega a_2 + \omega^2 a_4)$ bulunur.
:::

::: answer chk:kumm-hilbert90
1. $N(3 + 2\sqrt 2) = (3 + 2\sqrt 2)(3 - 2\sqrt 2) = 9 - 8 = 1$. $\gamma = 2 + \sqrt 2$ için
$$ \frac{\gamma}{\sigma(\gamma)} = \frac{2 + \sqrt 2}{2 - \sqrt 2} = \frac{(2 + \sqrt 2)^2}{2} = \frac{6 + 4\sqrt 2}{2} = 3 + 2\sqrt 2 . $$
2. $m^2 - n^2 = 7$ ve $2mn = 24$ olmalıdır. $(m, n) = (4, 3)$ ikilisi $16 - 9 = 7$, $24$ ve $16 + 9 = 25$ verir.
3. Polinomun $0, 1, 2$ noktalarındaki değerleri $\mathbb{F}_3$ içinde $-1$, $-1$ ve $5 = 2$ olur. Kökü olmayan bir kübik indirgenemezdir. Bu polinom $p = 3$ ve $a = 1$ için $x^p - x - a$ biçimindedir. Dolayısıyla @prop:kumm-artin-schreier gereğince parçalanma cismi $\mathbb{F}_3(\beta) = \mathbb{F}_{27}$, $\mathbb{F}_3$ üzerinde 3. dereceden devirlidir ve üreteci $\beta \mapsto \beta + 1$ olur. $\beta^3 = \beta + 1$ olduğundan bu üreteç Frobenius otomorfizmasıdır.
:::

::: answer chk:kumm-criterion
1. $\mathbb{Q} \subseteq \mathbb{Q}(\sqrt[3]{2})$ kulesinde $\alpha_1 = \sqrt[3]{2}$, $n_1 = 3$ ve $m_1 = x^3 - 2$ olur. $n = 3$ ile ispat, $M$'yi $(x^3 - 1)(x^3 - 2)$ polinomunun parçalanma cismi olarak alır; bu, derecesi 6 olan $\mathbb{Q}(\omega, \sqrt[3]{2})$ cismidir. $\mathbb{Q} \subseteq \mathbb{Q}(\omega) \subseteq \mathbb{Q}(\omega, \sqrt[3]{2})$ kulesi bir kök kulesidir ve öbür eşlenikler $\omega\sqrt[3]{2}$ ile $\omega^2\sqrt[3]{2}$ derecesi 1 olan adımlar ekler.
2. $L = \mathbb{Q}(\sqrt[4]{2}, i)$ olsun ve $\sigma$, $\sigma(\sqrt[4]{2}) = i\sqrt[4]{2}$ ve $\sigma(i) = i$ olan, mertebesi 4 olan eleman olsun. $D_4 \supset \langle\sigma\rangle \supset \langle\sigma^2\rangle \supset 1$ zincirini alın. $\sigma^2(\sqrt[4]{2}) = -\sqrt[4]{2}$ olduğundan $\sigma^2$, $\sqrt 2$ ve $i$ elemanlarını sabit bırakır. Sabit cisimler $\mathbb{Q} \subset \mathbb{Q}(i) \subset \mathbb{Q}(i, \sqrt 2) \subset L$ olup dereceleri 1, 2, 4 ve 8'dir. Her adım bir karekök ekler: $-1$'in, $2$'nin ve $\sqrt 2$'nin karekökünü.
3. Her $E_i/E_{i-1}$ adımı, $p_i$ asal mertebeli devirlidir ve @thm:kumm-cyclic, $E_{i-1}$ içinde ilkel bir $p_i$. dereceden birim kök ister. $K(\zeta)$ cismi, $\zeta^{n/p_i}$ elemanını yalnızca $p_i$, $n$'yi bölüyorsa sağlar. $p_i$, $\lvert H\rvert$ sayısını böldüğünden $\lvert H\rvert$ sayısının $n$'yi bölmesi yeterlidir.
:::

::: answer chk:kumm-cubic-quartic
1. $p = -3$ ve $q = 1$ ile $\delta^2 = -4p^3 - 27q^2 = 108 - 27 = 81 = 9^2$ olur. Yani $\delta \in \mathbb{Q}$ olur ve grubun her elemanı $\delta$'yı sabit bırakır, dolayısıyla grup $A_3$ içindedir. Kübik indirgenemez olduğundan grup, @ex:kumm-cyclic-cubic örneğindeki gibi $A_3 \cong \mathbb{Z}/3$ olur.
2. Burada $p = 4$, $q = 0$ ve $r = 2$ olduğundan $R(z) = z^3 - 8z^2 + 8z = z(z^2 - 8z + 8)$ olur ve kökleri $0$ ile $4 \pm 2\sqrt 2$ sayılarıdır. Kontrol için köklerin $x^2 = -2 \pm \sqrt 2$ eşitliğini sağladığına bakın. $x_2 = -x_1$ olan iki kök için $\theta = 0$ olur. $x_1^2 = -2 + \sqrt 2$ ve $x_3^2 = -2 - \sqrt 2$ için $x_1x_3 = \pm\sqrt 2$ ve $(x_1 + x_3)^2 = -4 \pm 2\sqrt 2$ olur, dolayısıyla $\theta = 4 \mp 2\sqrt 2$ bulunur.
3. Bir $\pi$ permütasyonu, $\{1, 2\}$ kümesini kendisine götürüyorsa $x_1 + x_2$ ifadesini sabit bırakır. Bunlar $e$, $(1\,2)$, $(3\,4)$ ve $(1\,2)(3\,4)$ permütasyonlarıdır. Bunlardan yalnızca $e$ ve $(1\,2)(3\,4)$, $V_4$ içindedir.
:::

## Alıştırmalar

::: solution exr:kumm-cardano-example
Burada $p = -6$ ve $q = -9$ olduğundan $q^2/4 + p^3/27 = 81/4 - 8 = 49/4$ ve $d = 7/2$ olur. O zaman $-q/2 + d = 9/2 + 7/2 = 8$ olduğundan $u = 2$ ve $v = 6/6 = 1$ olur. Kökler $u + v = 3$ ve şu sayılardır:
$$ \omega u + \omega^2 v = 2\omega + \omega^2 = \omega - 1 = \frac{-3 + i\sqrt 3}{2}, \qquad \omega^2 u + \omega v = \frac{-3 - i\sqrt 3}{2} , $$
burada $\omega + \omega^2 = -1$ kullanıldı. $x^2 + 3x + 3$ polinomunun kökleri $(-3 \pm \sqrt{9 - 12})/2 = (-3 \pm i\sqrt 3)/2$ olup bunlarla uyuşur.
:::

::: solution exr:kumm-pure-degree
$\zeta = -\omega^2$ ve $n = 6$ alın. $x^6 - 8$ için $(\sqrt 2)^6 = 8$ olduğundan $\alpha = \sqrt 2$ alın. $\mathbb{Q}(\omega) = \mathbb{Q}(\sqrt{-3})$ cismi $\sqrt 2$ elemanını içermez, dolayısıyla $d = [K(\sqrt 2) : K] = 2$ olur, grup $\mathbb{Z}/2$ olur ve $\alpha^2 = 2 \in K$ olur. $\mathbb{Q}$ üzerinde $x^6 - 8 = (x^2 - 2)(x^4 + 2x^2 + 4)$ olur.

$x^6 - 9$ için $\alpha^6 = 9$ olduğundan $\alpha = \sqrt[3]{3}$ alın. $[K(\alpha) : \mathbb{Q}]$ derecesi 2'ye ve 3'e bölünür ve $[K(\alpha) : K] \leq 3$ olur. Dolayısıyla $d = 3$ olur, grup $\mathbb{Z}/3$ olur ve $\alpha^3 = 3 \in K$ olur. $\mathbb{Q}$ üzerinde $x^6 - 9 = (x^3 - 3)(x^3 + 3)$ olur.
:::

::: solution exr:kumm-ferrari-exercise
Burada $p = -4$, $q = 8$ ve $r = -4$ olur. O zaman şunu elde ederiz:
$$ R(z) = z^3 + 8z^2 + 32z + 64 = (z + 4)(z^2 + 4z + 16) , $$
ve kökleri $-4$ ile $-2 \pm 2i\sqrt 3$ sayılarıdır. $m$ cinsinden kübik $m^3 - 4m^2 + 8m - 8 = (m - 2)(m^2 - 2m + 4)$ olur. $\theta = -4$ için $m = -\theta/2 = 2$ alın. O zaman $s = \sqrt 4 = 2$ ve $t = q/(2s) = 2$ olur. İkinci dereceden polinomlar şunlardır:
$$ x^2 - 2x + (-2 + 2 + 2) = x^2 - 2x + 2, \qquad x^2 + 2x + (-2 + 2 - 2) = x^2 + 2x - 2 . $$
Çarpımları $x^4 - 4x^2 + 8x - 4$ olur ve kökler $1 \pm i$ ile $-1 \pm \sqrt 3$ sayılarıdır. $1 \pm i$ çiftinin toplamı olması gerektiği gibi $s = 2$ olur.
:::

::: solution exr:kumm-norm-examples
1. $N(17 + 12\sqrt 2) = 289 - 288 = 1$. Eşleniği $3 - 2\sqrt 2$ kendi tersi olan $\gamma = 3 + 2\sqrt 2$ alın. O zaman $\gamma/\sigma(\gamma) = \gamma^2 = 9 + 12\sqrt 2 + 8 = 17 + 12\sqrt 2$ olur.
2. $N((-7 + 24i)/25) = (49 + 576)/625 = 1$. @prop:kumm-pythagorean önermesindeki gibi $m^2 - n^2 = -7$ ve $2mn = 24$ gerekir, dolayısıyla $(m, n) = (3, 4)$ olur. $\gamma = 3 + 4i$ ile
$$ \frac{\gamma}{\bar\gamma} = \frac{(3 + 4i)^2}{25} = \frac{-7 + 24i}{25} . $$
:::

::: solution exr:kumm-cyclic-quartic
$\beta^2 = 2 + \sqrt 2$ olduğundan $\mathbb{Q} \subseteq \mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}(\sqrt 2, \beta)$ kulesi bir kök kulesidir ve $\sqrt 2 = \beta^2 - 2$ elemanı $L$ içinde olduğundan kulenin tepesi $L$ olur. $\beta$ elemanı, 2 asalı için Eisenstein ölçütü gereğince indirgenemez olan $(x^2 - 2)^2 - 2 = x^4 - 4x^2 + 2$ polinomunun köküdür. Böylece $[L : \mathbb{Q}] = 4$ olur.

$\beta' = \sqrt{2 - \sqrt 2}$ olsun. O zaman $\beta\beta' = \sqrt{4 - 2} = \sqrt 2$ olduğundan $\beta' = \sqrt 2/\beta \in L$ olur. $x^4 - 4x^2 + 2$ polinomunun dört kökü olan $\pm\beta$ ve $\pm\beta'$ hepsi $L$ içindedir. Yani $L$ bir parçalanma cismidir ve $L/\mathbb{Q}$ 4. dereceden Galois genişlemesidir. $\sigma(\beta) = \beta'$ olan eleman $\sigma$ olsun. O zaman $\sigma(\sqrt 2) = \beta'^2 - 2 = -\sqrt 2$ olur ve şunu buluruz:
$$ \sigma^2(\beta) = \sigma(\sqrt 2/\beta) = -\sqrt 2/\beta' = -\beta . $$
Yani $\sigma^2 \neq 1$ olur ve $\sigma$ elemanının mertebesi 4'tür. Grup devirlidir.

@thm:kumm-cyclic, taban cismi içinde ilkel bir 4. dereceden birim kök ister ve $i \notin \mathbb{Q}$ olur. Gerçekten de $\alpha^4 \in \mathbb{Q}$ olan hiçbir $\alpha$ için $L = \mathbb{Q}(\alpha)$ olamaz. Aksi hâlde $\alpha$ elemanının minimal polinomu $x^4 - \alpha^4$ olurdu ve $L$ normal olduğundan $i\alpha$ elemanını içerirdi. Ama $L \subseteq \mathbb{R}$ ve $i\alpha$ gerçek değildir.
:::

::: solution exr:kumm-x6-minus-2
$\alpha = \sqrt[6]{2}$ gerçek olsun ve $\zeta = \zeta_6 = (1 + i\sqrt 3)/2$ alın. Parçalanma cismi $L = \mathbb{Q}(\alpha, \zeta)$ olur. Eisenstein ölçütü gereğince $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 6$ olur. $\mathbb{Q}(\alpha) \subseteq \mathbb{R}$ ve $\zeta$ gerçek olmadığından $[L : \mathbb{Q}(\alpha)] = 2$ ve $[L : \mathbb{Q}] = 12$ olur.

$x^5 - 2$ durumunda olduğu gibi, her $\sigma$ için $a \in (\mathbb{Z}/6)^\times = \{1, 5\}$ ile $\sigma(\zeta) = \zeta^a$ ve $\sigma(\alpha) = \zeta^b\alpha$ olur; sonra $\sigma(\zeta^k\alpha) = \zeta^{ak + b}\alpha$ bulunur. Gruptan $k \mapsto ak + b$ dönüşümlerine giden dönüşüm birebirdir. İki tarafın da $2 \cdot 6 = 12$ elemanı vardır, dolayısıyla bu dönüşüm örtendir. Bölüm grupları değişmeli olan bir zincir $G \supset T \supset 1$ zinciridir; burada $T$, $k \mapsto k + b$ ötelemelerinin devirli grubudur, sabit cismi $\mathbb{Q}(\zeta)$ olur ve $G/T \cong (\mathbb{Z}/6)^\times$ bölüm grubunun mertebesi 2'dir. `TestDerivedSeries` testi, $k \mapsto ak + b$ dönüşümlerinin 12. mertebeden bir grup oluşturduğunu denetler.
:::

::: solution exr:kumm-x7-minus-3
$\alpha = \sqrt[7]{3}$ ve $\zeta = \zeta_7$ olsun. 3 asalı için Eisenstein ölçütü gereğince $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 7$ olur ve $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 6$ olur. İkisi de en çok $6 \cdot 7 = 42$ olan $[L : \mathbb{Q}]$ derecesini böler. Yani mertebe 42'dir ve @prop:kumm-x5-minus-2 önermesindeki gibi grup, $\mathbb{Z}/7$ üzerinde $a \neq 0$ olan $k \mapsto ak + b$ dönüşümlerinin grubudur.

Bu grubun $T$ ötelemelerine göre bölüm grubu $(\mathbb{Z}/7)^\times$ olup değişmelidir, dolayısıyla komütatör alt grubu $T$ içindedir. $k \mapsto 3k$ ve $k \mapsto k + 1$ dönüşümlerinin komütatörü birim dönüşümden farklı bir ötelemedir ve $T$ asal mertebeli (7) olduğundan komütatör alt grubu $T$ olur. O zaman $T' = 1$ olur. Türetilmiş seri, mertebeleri 42, 7, 1 olan $G \supset T \supset 1$ serisidir; `TestDerivedSeries` bunu denetler. Ötelemeler $\zeta$ elemanını sabit bırakır ve $\lvert T\rvert = 7 = [L : \mathbb{Q}(\zeta)]$ olduğundan $T$ alt grubunun sabit cismi $\mathbb{Q}(\zeta)$ olur. $k \mapsto ak$ dönüşümleri $\alpha_0 = \alpha$ elemanını sabit bırakır ve bunlardan $6 = [L : \mathbb{Q}(\alpha)]$ tane vardır, dolayısıyla sabit cismi $\mathbb{Q}(\alpha)$ olan alt grubu oluştururlar.
:::

::: solution exr:kumm-pythagorean-triples
1. $(m, n) = (3, 2)$ ikilisi $(5, 12, 13)$ verir. Sonra $(4, 1)$ ikilisi $(15, 8, 17)$ verir ve $(5, 2)$ ikilisi $(21, 20, 29)$ verir. Bu ikisinde çift sayı olan dik kenar $2mn$ ikinci sırada gelir, yani dik kenarların yeri değişmiştir.
2. Bir $\ell$ asalı $m^2 + n^2$ sayısını ve $2mn$ sayısını bölsün. $m - n$ tek sayı olduğundan $m, n$ sayılarından biri çift sayı, öbürü tek sayıdır; bu yüzden $m^2 + n^2$ tek sayıdır ve $\ell \neq 2$ olur. O zaman $\ell$, $mn$ sayısını böler; diyelim $\ell \mid m$. $\ell \mid m^2 + n^2$ olduğundan $\ell \mid n^2$ olur, yani $\ell \mid n$ olur; bu da $\gcd(m, n) = 1$ ile çelişir. Yani $2mn$ ile $m^2 + n^2$ sayılarının ortak asal çarpanı yoktur.
:::

::: solution exr:kumm-casus-x3-3x-1
Burada $p = -3$ ve $q = 1$ olduğundan $q^2/4 + p^3/27 = 1/4 - 1 = -3/4$ ve $d = i\sqrt 3/2$ olur. O zaman $u^3 = -1/2 + i\sqrt 3/2 = \omega$ olur. $\zeta^3 = \omega$ olacak biçimde $u = \zeta = e^{2\pi i/9}$ alın. O zaman $v = 1/u = \zeta^{-1}$ olur ve $\omega = \zeta^3$ ile kökler şunlardır:
$$ \zeta + \zeta^{-1} = 2\cos\tfrac{2\pi}{9}, \qquad \zeta^4 + \zeta^{-4} = 2\cos\tfrac{8\pi}{9}, \qquad \zeta^7 + \zeta^{-7} = 2\cos\tfrac{4\pi}{9} . $$
Bunlar @ex:kumm-cyclic-cubic örneğindeki $a_1$, $a_4$ ve $a_2$ sayılarıdır. Orada $r_1 = 3\zeta$ olduğundan, @thm:kumm-cubic teoremini izleyen not gereğince $u = r_1/3$ olur. $u$ küpkökü bir 9. dereceden birim köktür: formül kök olarak $\zeta_9$ birim kökünü alır.
:::

::: solution exr:kumm-norm-f9
$\mathbb{F}_9/\mathbb{F}_3$ genişlemesinin grubu $\{1, \sigma\}$ ve $\sigma(\beta) = \beta^3$ olur. @prop:kumm-norm-product gereğince $N(\beta) = \beta\beta^3 = \beta^4$ olur. Normu 1 olan elemanlar $x^4 - 1$ polinomunun kökleri olan $1, -1, i, -i$ elemanlarıdır. $\gamma \neq 0$ için $\gamma/\sigma(\gamma) = \gamma^{-2}$ olur. Yani:

- $\gamma = 1$ için sonuç 1, $\gamma = i$ için $i^{-2} = -1$ olur;
- $\gamma = 1 + i$ için $(1 + i)^2 = 2i$ olduğundan sonuç $(2i)^{-1} = 2 \cdot (-i) = i$ olur;
- $\gamma = 1 - i$ için $(1 - i)^2 = -2i = i$ olduğundan sonuç $i^{-1} = -i$ olur.
:::

::: solution exr:kumm-artin-schreier-fp
Her $c \in \mathbb{F}_p$ için $c^p - c = 0 \neq a$ olduğundan polinomun $\mathbb{F}_p$ içinde kökü yoktur. @prop:kumm-artin-schreier gereğince polinom indirgenemezdir ve parçalanma cismi $\mathbb{F}_p(\beta)$, $\mathbb{F}_p$ üzerinde $p$. dereceden olduğundan $\mathbb{F}_{p^p}$ olur. Frobenius otomorfizması $\beta$ elemanını $\beta^p = \beta + a$ elemanına götürür, dolayısıyla $k$. kuvveti $\beta$ elemanını $\beta + ka$ elemanına götürür. $\mathbb{F}_p$ içinde $ka = 1$ ise bu $\beta + 1$ olur. Yani $\beta \mapsto \beta + 1$ dönüşümü, $k \equiv a^{-1} \pmod p$ için $\operatorname{Fr}^k$ olur.
:::

::: solution exr:kumm-compute-formulas
Kübikler `Cubic(1, -2, 5)` ve `Cubic(-3, 0, 7)`, dördüncü dereceden polinomlar `Ferrari(1, 1, 1, 1)` ve `Ferrari(0, 5, 0, 4)` olur. `TestAgainstNewton` testi bu dördünü çalıştırır ve her listenin, sıra farkıyla, $10^{-7}$ duyarlıkla `NewtonRoots` ile uyuştuğunu denetler. $x^4 + 5x^2 + 4 = (x^2 + 1)(x^2 + 4)$ polinomunun kökleri $\pm i$ ve $\pm 2i$ olur. İlk dördüncü dereceden polinom için $x^5 - 1 = (x - 1)(x^4 + x^3 + x^2 + x + 1)$ olduğundan kökleri $k = 1, 2, 3, 4$ için $e^{2\pi ik/5}$ olur. `TestFifthRoots` testi, `Ferrari` fonksiyonunun verdiği köklerin beşinci kuvvetinin 1 olduğunu ve köklerin 1 olmadığını denetler.
:::

::: solution exr:kumm-lean-x5-minus-2
Lemma, $n$ ve $a$ değerlerini açıkça alır.

```lean
open Polynomial in
example : Group.IsSolvable ((X ^ 5 - C (2 : ℚ)).Gal) := by
  exact gal_X_pow_sub_C_isSolvable 5 2
```

Mathlib içindeki ispatı @sec:kumm-pure kısmını izler. Parçalanma cismi, grubu değişmeli olan $x^n - 1$ polinomunun parçalanma cismini içerir ve onun üzerinde $x^n - a$ polinomunun grubu da değişmelidir.
:::

::: solution exr:kumm-xp-minus-a
$a = 0$ ise 0 bir köktür. $a \neq 0$ olsun ve $\alpha$, bir $E$ parçalanma cismindeki bir kök olsun. $x^p - a$ polinomunun $E$ içindeki $p$ kökü birbirinden farklıdır, çünkü türev $px^{p-1}$ yalnızca 0'da sıfırdır. Köklerin $\alpha$'ya bölümleri $p$. dereceden birim köklerdir, yani kökler $\eta^p = 1$ olan $\eta\alpha$ sayılarıdır. $x^p - a = gh$ olsun; burada $g$ monik ve derecesi $d$, $0 < d < p$. $g$ polinomunun sabit terimi $d$ kökün çarpımının $\pm$ katıdır, dolayısıyla $\eta^p = 1$ olan bir $\eta$ için $\pm\eta\alpha^d$ olur. Yani $b = \eta\alpha^d$ elemanı $K$ içindedir ve $b^p = \alpha^{dp} = a^d$ olur. $p$ asal ve $0 < d < p$ olduğundan $ud + vp = 1$ olacak $u, v$ tam sayıları vardır. O zaman $c = b^ua^v \in K$ olur ve şunu buluruz:
$$ c^p = a^{du}a^{vp} = a , $$
yani $c$, $x^p - a$ polinomunun $K$ içindeki bir köküdür.
:::

::: solution exr:kumm-same-field
@exr:kumm-xp-minus-a gereğince $x^p - a$ ve $x^p - b$ indirgenemezdir, çünkü $K$ içinde bir kök olsaydı $a$ ya da $b$ bir $p$. kuvvet olurdu. Yani $K(\alpha)$ ve $K(\beta)$ cisimlerinin $K$ üzerindeki dereceleri $p$ olur ve @thm:kumm-pure gereğince ikisi de Galois ve devirlidir.

$b = a^kc^p$ olsun. O zaman $(\alpha^kc)^p = b$ olur, yani $\alpha^kc$, $x^p - b$ polinomunun köküdür. Öbür kökler, $K$ içindeki $p$. dereceden birim kökler olan $\eta$ için $\eta\alpha^kc$ sayılarıdır. Yani $\beta \in K(\alpha)$ olur ve ikisinin de derecesi $p$ olduğundan $K(\beta) = K(\alpha)$ olur.

Tersine, $K(\alpha) = K(\beta)$ olsun ve $\sigma$ grubun üreteci olsun; ilkel bir $p$. dereceden birim kök $\zeta$ için $\sigma(\alpha) = \zeta\alpha$ olsun. $\sigma(\beta)$ elemanı $x^p - b$ polinomunun köküdür, dolayısıyla $0 \leq k < p$ olan bir $k$ için $\sigma(\beta) = \zeta^k\beta$ olur. Burada $\beta \notin K$ ve $\sigma$ grubu ürettiğinden $k \neq 0$ olur. O zaman şunu buluruz:
$$ \sigma(\beta/\alpha^k) = \zeta^k\beta/(\zeta^k\alpha^k) = \beta/\alpha^k , $$
yani $c = \beta/\alpha^k$ elemanı grup tarafından sabit bırakılır ve $K$ içindedir. Dolayısıyla $b = \beta^p = c^p\alpha^{kp} = a^kc^p$ olur.
:::

::: solution exr:kumm-casus
$x_1, x_2, x_3$ gerçek kökler olsun ve $\delta = (x_1 - x_2)(x_1 - x_3)(x_2 - x_3)$ alın; bu, $\delta^2 \in K$ olan gerçek bir sayıdır. Bir kökün, $R/K$ kök genişlemesi olan bir $R \subseteq \mathbb{R}$ cismi içinde olduğunu varsayın. O zaman $R(\delta) \subseteq \mathbb{R}$ olur ve $K' = K(\delta)$ üzerinde bir kök genişlemesidir. Kübik $K'$ üzerinde indirgenemez kalır: $K'$ içinde bir kök, $K$ üzerinde en çok 2. dereceden olurdu, 3. dereceden değil. Dolayısıyla $K$ yerine $K'$ alabilir ve $\delta \in K$ varsayabiliriz.

@sec:kumm-radicals kısmındaki gibi, tepesi bir kök içeren, üsleri asal olan bir kök kulesi $K = K_0 \subseteq \dots \subseteq K_r \subseteq \mathbb{R}$ alın. $f$ polinomunun $K_i$ içinde kökü olan en küçük indeks $i$ olsun. O zaman $i \geq 1$ olur ve $f$, $K_{i-1}$ üzerinde indirgenemezdir, çünkü indirgenebilir bir kübiğin kökü vardır. $K_i = K_{i-1}(\alpha)$ yazın; burada $\alpha^p \in K_{i-1}$, $p$ asal ve $\alpha \notin K_{i-1}$ olur.

$x^p - \alpha^p$ polinomu $K_{i-1}$ üzerinde indirgenemezdir. Aksi hâlde @exr:kumm-xp-minus-a gereğince $K_{i-1} \subseteq \mathbb{R}$ içinde bir kökü olurdu. Gerçek kökleri $p$ tek sayı ise $\alpha$, $p = 2$ ise $\pm\alpha$ olur ve hiçbiri $K_{i-1}$ içinde değildir. Yani $[K_i : K_{i-1}] = p$ olur. $K_i$ içindeki bir $x_1$ kökünün $K_{i-1}$ üzerindeki derecesi 3 olduğundan 3, $p$'yi böler ve $p = 3$ olur. Dolayısıyla $K_i = K_{i-1}(x_1)$ olur.

Öbür kökler de $K_i$ içindedir. Gerçekten $x_2 + x_3$, $-x_1$ eksi monik $f$ polinomundaki $x^2$ katsayısıdır ve $x_2 - x_3 = \delta/((x_1 - x_2)(x_1 - x_3)) = \delta/f'(x_1)$ olur; burada $\delta \in K_{i-1}$ olur. Yani $K_i$, $f$ polinomunun $K_{i-1}$ üzerindeki bir parçalanma cismidir ve normaldir. İndirgenemez $x^3 - \alpha^3$ polinomunun $\alpha$ kökünü içerdiğinden $\omega\alpha$ elemanını da içerir. Ama $\omega\alpha$ gerçek değildir ve $K_i \subseteq \mathbb{R}$ olur. Bu çelişki iddiayı ispatlar.
:::

::: solution exr:kumm-prime-degree
$c$ bir $p$-devir ve $\tau = (a\ b)$, $S_p$ içinde bir transpozisyon olsun. Bir $c^k$ kuvveti $a$ noktasını $b$ noktasına götürür. $p$ asal ve $c^k \neq e$ olduğundan $c^k$ yine bir $p$-devirdir. Noktaları $c^k = (1\ 2\ \cdots\ p)$ ve $\tau = (1\ 2)$ olacak biçimde numaralandırın. $\tau$ elemanını $c^k$ kuvvetleriyle eşlemek, her $i < p$ için $(i\ i{+}1)$ verir. Bunlar bütün transpozisyonları üretir, çünkü $(i\ j{+}1) = (j\ j{+}1)(i\ j)(j\ j{+}1)$ olur ve transpozisyonlar $S_p$ grubunu üretir (@prop:alt-transpositions-generate).

$G$ Galois grubu $p$ kökü sadık biçimde permüte eder, dolayısıyla $G \subseteq S_p$ olur. $f$ indirgenemez olduğundan $p$, $\lvert G\rvert$ sayısını böler (@prop:ftgt-transitive önermesinin 3. maddesi), dolayısıyla Cauchy teoremi gereğince $G$ içinde mertebesi $p$ olan, yani bir $p$-devir olan bir eleman vardır. Karmaşık eşlenik alma, parçalanma cismini kendisine götürür ve $G$ içinde bir eleman verir. Bu eleman $p - 2$ gerçek kökü sabit bırakır ve öbür ikisinin yerini değiştirir, yani bir transpozisyondur. Dolayısıyla $G = S_p$ olur. $p \geq 5$ için $S_p$ çözülebilir değildir (@thm:solv-sn), bu yüzden @thm:kumm-criterion gereğince $f$ köklerle çözülebilir değildir.

$x^5 - 6x + 3$ polinomunun indirgenemezliğini 3 asalı için Eisenstein ölçütü verir. Türev $5x^4 - 6$, $\pm(6/5)^{1/4} \approx \pm 1.0466$ noktalarında sıfırdır ve orada $f$ yaklaşık $8.02$ ve $-2.02$ değerlerini alır. Yani $f$ polinomunun $-1.6709$, $0.5055$ ve $1.4016$ civarında üç gerçek kökü vardır ve grubu $S_5$ olur.
:::

::: solution exr:kumm-ars-magna
1. Parçalar $a$, $x$, $c$ olsun; $a/x = x/c$ ve $ax = 6$ olsun. O zaman $a = 6/x$ ve $c = x^2/a = x^3/6$ olur. $6/x + x + x^3/6 = 10$ koşulu $6x$ ile çarpılınca $36 + 6x^2 + x^4 = 60x$ verir.
2. Burada $f = x^4 + 6x^2 - 60x + 36$ olduğundan $p = 6$, $q = -60$ ve $r = 36$ olur. @alg:kumm-ferrari algoritmasındaki kübik şudur:
$$ m^3 + 6m^2 + \frac{36 - 144}{4}m - \frac{3600}{8} = m^3 + 6m^2 - 27m - 450 . $$
$m = y - 2$ kaydırması onu $y^3 - 39y - 380$ polinomuna çevirir ve Cardano formülü gerçek kök olarak $y = \sqrt[3]{190 + \sqrt{33\,903}} + \sqrt[3]{190 - \sqrt{33\,903}}$ değerini verir. Yani $m \approx 7.0098$ olur. O zaman $s = \sqrt{2m} \approx 3.7443$ ve $t = q/(2s) \approx -8.0122$ olur. İlk ikinci dereceden polinom $x^2 - sx + (3 + m + t) \approx x^2 - 3.7443x + 1.9976$ olur ve kökleri $x \approx 3.0999$ ile $x \approx 0.6444$ olur. İkinci polinomun gerçek kökü yoktur. İki çözüm de işe yarar: $x \approx 3.0999$ için parçalar yaklaşık $1.9356$, $3.0999$ ve $4.9646$ olur.
:::

::: solution exr:kumm-lagrange-quartic
1. $p - \theta_1 = e_2 - (x_1 + x_2)(x_3 + x_4)$ olur; burada $e_2$, altı $x_ix_j$ çarpımının toplamıdır. $(x_1 + x_2)(x_3 + x_4)$ çarpımı, $i \in \{1, 2\}$ ve $j \in \{3, 4\}$ olan dört $x_ix_j$ çarpımının toplamıdır. Geriye $x_1x_2 + x_3x_4 = \varphi_1$ kalır. Öbür ikisi de benzerdir.
2. $\theta_i$ sayıları $R$ polinomunun kökleridir, dolayısıyla $\varphi_i = p - \theta_i$ sayıları $-R(p - z)$ polinomunun kökleridir. Açınca şunu buluruz:
$$ -R(p - z) = z^3 - pz^2 - 4rz + 4pr - q^2 . $$
3. $\varphi_1$ yalnızca $\{\{1, 2\}, \{3, 4\}\}$ bölünüşüne bağlıdır ve bir permütasyon, ancak ve ancak bu bölünüşü kendisine götürüyorsa $\varphi_1$ ifadesini sabit bırakır. @thm:kumm-quartic teoreminin 4. maddesi gereğince bu permütasyonlar, $S_3$ grubunun 2. mertebeden bir alt grubunun ters görüntüsünü oluşturur. Bu ters görüntünün $4 \cdot 2 = 8$ elemanı vardır: $V_4$, $(1\,2)$, $(3\,4)$, $(1\,3\,2\,4)$ ve $(1\,4\,2\,3)$. Bu, köşeleri sırayla $1, 3, 2, 4$ olan karenin grubudur, yani 8. mertebeden bir dihedral gruptur.
:::

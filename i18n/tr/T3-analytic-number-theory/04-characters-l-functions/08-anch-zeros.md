---
title: "L-fonksiyonlarının sıfırları"
source: content/T3-analytic-number-theory/04-characters-l-functions/08-anch-zeros.md
source_hash: "cd1906fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $\chi$, $q > 1$ modülünde, paritesi $a$ olan ilkel bir karakterdir.

## Aşikâr ve aşikâr olmayan sıfırlar

::: proposition prop:anch-zeros (Sıfırların bulunduğu yerler)
1. $\xi(s, \chi)$'nin bütün sıfırları $0 \le \sigma \le 1$ [[critical-strip|kritik şeridindedir]]. Bunlar, aynı mertebelerle, $L(s, \chi)$'nin $0 \le \sigma \le 1$ olan sıfırlarıdır; yalnız $a = 0$ için $s = 0$'daki mertebe bir eksiktir.
2. $L(s, \chi)$'nin bütün öteki sıfırları basittir ve $a + 2k > 0$ olan $k \ge 0$ tam sayıları için $-a - 2k$ noktalarındadır.
3. $\rho$, $\xi(s, \chi)$'nin bir sıfırıysa $1 - \bar\rho$ da onun bir sıfırıdır, $\bar\rho$ ve $1 - \rho$ da $\xi(s, \bar\chi)$'nin sıfırlarıdır; mertebeler aynıdır.
:::

::: proof
$\sigma > 1$ için @eq:anch-xi içindeki çarpanların hiçbiri $0$ değildir. @eq:anch-functional-equation gereğince $\sigma < 0$ için de $\xi(s, \chi) \neq 0$'dır. Gama çarpanının sıfırı yoktur ve $k \ge 0$ olmak üzere $-a - 2k$ noktalarında basit kutupları vardır. $a + 2k > 0$ olan bir kutupta $\xi(s, \chi)$ fonksiyonu sonludur ve $0$ değildir, dolayısıyla $L(s, \chi)$'nin basit bir sıfırı vardır. $a = 0$ için $s = 0$'da da bir kutup vardır ve bu, $L$'nin sıfırının mertebesini bir düşürür. Bütün öteki noktalarda mertebeler eşittir. Madde 3, @eq:anch-xi-reflection ve $\overline{\xi(\bar s, \chi)} = \xi(s, \bar\chi)$'dir.
:::

$\chi$ çift karakterken $0, -2, -4, \dots$, tek karakterken $-1, -3, -5, \dots$ sıfırları [[trivial-zero|aşikâr sıfırlardır]]. $\xi(s, \chi)$'nin sıfırları $L(s, \chi)$'nin [[nontrivial-zero|aşikâr olmayan sıfırlarıdır]]. Bunları $\rho = \beta_\rho + i \gamma_\rho$ diye yazar ve mertebeleri kadar yineleriz. Karmaşık bir karakter için geriye yalnızca $\rho \mapsto 1 - \bar\rho$ simetrisi, yani $\sigma = \frac12$ doğrusuna göre yansıma kalır.

::: example ex:anch-complex-zeros (Gerçek eksene göre simetri yok)
$5$ modülünde $\chi(2) = i$ olan karakter için $|\gamma_\rho| \le 10$ olan sıfırlar kritik doğru üzerinde, $-9.4429$, $-4.1329$, $6.1836$ ve $8.4572$ yüksekliklerindedir. $\bar\chi$ için bütün işaretler değişir. Gerçek $\chi_{-4}$ karakteri için sıfırlar $\frac12 \pm i\gamma$ çiftleri hâlinde gelir (@fig:anch-strip).
:::

::: figure fig:anch-strip {fig=t3-anch-strip width=0.95}
$L(s, \chi_{-4})$'ün $\sigma > -8$ ve $|t| \le 30$ olan sıfırları. Burada $t$ sağa, $\sigma$ yukarıya doğru artar. $20$ aşikâr olmayan sıfır (noktalar) kritik doğru (kesikli) üzerindedir. Aşikâr sıfırlar (çemberler) $-1, -3, -5, -7$'dir. Şerit gölgelidir.
:::

Bölüm 5, her $\chi \neq \chi_0$ için $L(1, \chi) \neq 0$ olduğunu bu kısım olmadan ispatlar. Bu yüzden onu burada kullanabiliriz.

::: remark rem:anch-imprimitive (İlkel olmayan bir karakterin sıfırları)
$q$ modülündeki $\chi$'yi $f > 1$ modülündeki $\chi^*$ ilkel karakteri indüklesin. @eq:anch-l-induced gereğince $L(s, \chi)$'nin sıfırları, $L(s, \chi^*)$'ın sıfırları ile, $p \mid q$ ve $p \nmid f$ olan asallar için $1 - \chi^*(p) p^{-s}$'nin sıfırlarıdır. $\chi^*(p) = e(\alpha)$ ise yeni sıfırlar, $\sigma = 0$ doğrusu üzerindeki $\frac{2\pi i (\alpha + k)}{\log p}$, $k \in \mathbb{Z}$, noktalarıdır. $12$ modülünde $\chi_{-4}$'ten indüklenmiş karakter için $\chi^*(3) = -1$'dir ve yeni sıfırların yükseklikleri $\pm 2.8596, \pm 8.5788, \dots$'dir.
:::

## Çarpım

::: theorem thm:anch-product (Sıfırlar üzerinden çarpım)
$\chi$, $q > 1$ modülünde $L(1, \chi) \neq 0$ olan ilkel bir karakter olsun ve $\rho$, mertebeleri kadar yinelenerek, $L(s, \chi)$'nin aşikâr olmayan sıfırlarını dolaşsın. O zaman her $\varepsilon > 0$ için $\sum_\rho |\rho|^{-1 - \varepsilon} < \infty$'dur, sonsuz sayıda $\rho$ vardır ve
$$ \xi(s, \chi) = \xi(0, \chi) \, e^{B(\chi) s} \prod_\rho \Big( 1 - \frac s\rho \Big) e^{s/\rho} , $$ {#eq:anch-product}
burada çarpım mutlak ve yerel düzgün yakınsar. Sabit $B(\chi) = \frac{\xi'}{\xi}(0, \chi)$'dir ve
$$ B(\bar\chi) = \overline{B(\chi)} , \qquad \operatorname{Re} B(\chi) = - \sum_\rho \operatorname{Re} \frac1\rho . $$ {#eq:anch-b-sum}
Son toplamın terimleri $\ge 0$'dır ve bu toplam yakınsar.
:::

::: proof
*Adım 1: büyüme.* $\sigma \ge \frac12$ için @eq:anch-l-tail içindeki ikinci sınır $|L(s, \chi)| \le 2q|s|$'dir. @thm:anzf-stirling gereğince $\sigma \ge \frac12$ ve $|s| \ge 2$ için $\log |\Gamma(\frac{s + a}{2})| \le C |s| \log |s|$'dir. Demek ki orada, $q$'ya bağlı bir $C'$ sabitiyle $|\xi(s, \chi)| \le \exp(C' |s| \log |s|)$ olur. $|W(\chi)| = 1$ olduğundan fonksiyonel denklem $\sigma < \frac12$ için aynısını verir. Gerçek $\sigma \ge 2$ için $|L(\sigma, \chi)| \ge 2 - \zeta(2) > 0.35$'tir ve Stirling formülü $\frac1\sigma \log |\xi(\sigma, \chi)| \to \infty$ verir. Demek ki $\xi(s, \chi)$'nin mertebesi $1$'dir ve $\xi(s, \chi)$, bir $P$ polinomuyla $P(s) e^{Bs}$ biçiminde değildir.

*Adım 2: çarpım.* $L(1, \chi) \neq 0$ olduğundan $L(1, \bar\chi) = \overline{L(1, \chi)} \neq 0$ ve $\xi(0, \chi) = W(\chi) \xi(1, \bar\chi) \neq 0$'dır. @prop:ent-zero-count, $\sum |\rho|^{-1 - \varepsilon}$'nun yakınsaklığını, $p = 1$ ile @thm:ent-hadamard da @eq:anch-product eşitliğini verir. Sonlu sayıda $\rho$ olsaydı sağ taraf, Adım 1'e aykırı olarak, $P(s) e^{Bs}$ olurdu.

*Adım 3: sabit.* @eq:ent-log-derivative gereğince, sıfırların dışında,
$$ \frac{\xi'}{\xi}(s, \chi) = B(\chi) + \sum_\rho \Big( \frac{1}{s - \rho} + \frac1\rho \Big) , $$ {#eq:anch-xi-log-derivative}
ve seri mutlak yakınsar. $s = 0$'da sol taraf $B(\chi)$'dir. $\xi(\bar s, \chi)$'nin eşleniği $\xi(s, \bar\chi)$'dir, dolayısıyla $B(\bar\chi) = \overline{B(\chi)}$ olur. Fonksiyonel denklem gereğince $\frac{\xi'}{\xi}(0, \chi) = - \frac{\xi'}{\xi}(1, \bar\chi)$'dir. $\bar\chi$ için sıfırlar $\bar\rho$'lardır. Demek ki $B(\chi) = - B(\bar\chi) - \sum_\rho \big( \frac{1}{1 - \bar\rho} + \frac{1}{\bar\rho} \big)$'dur. Gerçek kısımları alın. $0 \le \beta_\rho \le 1$ ve $\sum |\rho|^{-2} < \infty$ olduğundan $\operatorname{Re} \frac{1}{\bar\rho} = \frac{\beta_\rho}{|\rho|^2}$ ve $\operatorname{Re} \frac{1}{1 - \bar\rho}$ terimleri $\ge 0$'dır ve toplamları yakınsaktır. $\rho \mapsto 1 - \bar\rho$ sıfırları permüte ettiğinden bu toplamlar eşittir. Demek ki $2 \operatorname{Re} B(\chi) = -2 \sum_\rho \operatorname{Re} \frac1\rho$ olur.
:::

::: corollary cor:anch-log-derivative (Logaritmik türev)
$\chi$, $q > 1$ modülünde ilkel bir karakter olsun. $L(s, \chi)$'nin sıfırı ve gama çarpanının kutbu olmayan her $s$ için
$$ \frac{L'}{L}(s, \chi) = B(\chi) - \frac12 \log \frac q\pi - \frac12 \, \frac{\Gamma'}{\Gamma}\Big( \frac{s + a}{2} \Big) + \sum_\rho \Big( \frac{1}{s - \rho} + \frac1\rho \Big) , $$ {#eq:anch-log-derivative}
$$ \operatorname{Re} \frac{L'}{L}(s, \chi) = - \frac12 \log \frac q\pi - \frac12 \operatorname{Re} \frac{\Gamma'}{\Gamma}\Big( \frac{s + a}{2} \Big) + \sum_\rho \operatorname{Re} \frac{1}{s - \rho} . $$ {#eq:anch-log-derivative-real}
:::

::: proof
@thm:anch-product teoreminin varsayımı Bölüm 5 gereğince sağlanır. @eq:anch-xi eşitliğinin logaritmik türevini alın ve @eq:anch-xi-log-derivative eşitliğini kullanın. İkinci formül için gerçek kısımları alın. $\operatorname{Re} \frac1\rho$ terimlerinin toplamı, @eq:anch-b-sum gereğince $\operatorname{Re} B(\chi)$'yi götürür.
:::

Bölüm 6'ya ikinci formül gerekir. $\sigma > 1$ için her $\operatorname{Re} \frac{1}{s - \rho} = \frac{\sigma - \beta_\rho}{|s - \rho|^2}$ terimi pozitiftir.

## Şeritteki büyüklük

::: proposition prop:anch-convexity (Dışbükeylik sınırı)
$\varepsilon > 0$ olsun. $q > 1$ modülündeki her ilkel $\chi$ karakteri, $0 \le \sigma \le 1$ ve bütün gerçek $t$'ler için
$$ L(\sigma + it, \chi) = O_\varepsilon\Big( \big( q (|t| + 2) \big)^{\frac{1 - \sigma}{2} + \varepsilon} \Big) . $$ {#eq:anch-convexity}
Sabit yalnızca $\varepsilon$'a bağlıdır.
:::

::: proof
$L$'yi iki doğru üzerinde sınırlar ve @thm:anzf-phragmen-lindelof teoremini kullanırız. $\varepsilon \le 1$ varsayabiliriz. $\sigma = 1 + \varepsilon$ doğrusu üzerinde $|L(s, \chi)| \le \zeta(1 + \varepsilon)$'dur. $\sigma = -\varepsilon$ doğrusu üzerinde @eq:anch-l-asymmetric fonksiyonel denklemi şunu verir:
$$ |L(-\varepsilon + it, \chi)| = O_\varepsilon\Big( \big( q (|t| + 2) \big)^{\frac12 + \varepsilon} \Big) . $$ {#eq:anch-left-line}
$|t| \ge 2$ için bu, @eq:anch-factor-size bağıntısıdır. $|t| \le 2$ için gama fonksiyonlarının oranı, $t$'ye göre sürekli olduğundan, $\varepsilon$ cinsinden sınırlıdır.

Şimdi gerçek bir $t_0$'ı sabit tutun, $Q = q (|t_0| + 2)$ alın ve $z = x + iy$ için şu olsun:
$$ G(z) = L(z + it_0, \chi) \, Q^{\frac{z - 1 - \varepsilon}{2}} \, e^{z^2} \qquad (-\varepsilon \le x \le 1 + \varepsilon) . $$
Burada $|e^{z^2}| \le e^4 e^{-y^2}$'dir. @eq:anch-l-polynomial gereğince $G$ fonksiyonu bu şeritte sınırlıdır, dolayısıyla @eq:anzf-pl-growth koşulunu sağlar. Sağ kenarda $|G(z)| \le e^4 \zeta(1 + \varepsilon)$'dur. Sol kenarda $|t_0 + y| + 2 \le (|t_0| + 2)(1 + |y|)$'dir, dolayısıyla @eq:anch-left-line gereğince $|G(z)| = O_\varepsilon\big( (1 + |y|)^{\frac12 + \varepsilon} e^{-y^2} \big) = O_\varepsilon(1)$ olur. Demek ki bütün şeritte $|G(z)| = O_\varepsilon(1)$'dir. $z = \sigma$'da bu, $|L(\sigma + it_0, \chi)| = O_\varepsilon\big( Q^{\frac{1 + \varepsilon - \sigma}{2}} \big)$ olduğunu söyler.
:::

İlkel olmayan bir karakter için @eq:anch-l-induced içindeki sonlu çarpım en çok $2^{\omega(q)}$ kadar bir çarpan ekler.

::: check chk:anch-zeros
1. $\chi$ çift, ilkel ve karmaşık bir karakter olsun. $L(s, \bar\chi)$'nin aşikâr sıfırları nelerdir?
2. $L(s, \chi)$'nin bir $\rho = 0.6 + 7i$ sıfırı, $L(s, \chi)$'nin ya da $L(s, \bar\chi)$'nin $0$ olduğu üç nokta daha verirdi. Hangi fonksiyon için hangi noktalar?
:::

---
title: İntegraller ve Maschke teoremi
source: content/F14-monoidal-categories/09-representation-categories/06-rphf-integrals.md
source_hash: "cd357452"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir grup cebirinin $t = \sum_{g \in G} g$ elemanı bütün $h \in G$ için $ht = t$ eşitliğini sağlar. Maschke teoreminin ispatı $t$'yi $|G|$'ye böler ve onunla bir ortalama alır (@eq:msk-average-projection). Sonlu boyutlu bir Hopf cebirinde $t$'nin yerini hangi eleman alır? Ve ne zaman bölebiliriz?

::: definition def:rphf-integral (İntegral)
$H$, $K$ üzerinde bir Hopf cebiri olsun. Bütün $h \in H$ için $ht = \varepsilon(h) t$ olan bir $t \in H$ elemanına $H$ **Hopf cebirinde integral** (integral in a Hopf algebra), daha açık olarak sol integral denir. Bir sağ integral bütün $h$ için $th = \varepsilon(h) t$ eşitliğini sağlar.
:::

::: example ex:rphf-integrals (Üç integral)
1. Sonlu bir $G$ grubu için $K[G]$ içinde $t = \sum_g a_g g$ üzerindeki koşul, $h \in G$ için $ht = t$'dir. Demek ki bütün $a_g$'ler eşittir ve sol integraller $\sum_g g$'nin katlarıdır. Bunlar aynı zamanda sağ integrallerdir.
2. $K^G$ içinde $\varepsilon(f) = f(1)$'dir. Bütün $f$ için $ft = f(1) t$ koşulu, $t$'nin $1$ dışında 0 olduğunu söyler. Demek ki integraller $\delta_1$'in katlarıdır.
3. Tabanı $1, g, x, gx$ olan $H$ Sweedler cebirinde $t = x + gx = (1 + g) x$ elemanı bir sol integraldir, çünkü $gt = t$ ve $xt = xgx = -gx^2 = 0$'dır. Bir sağ integral $x - gx = x(1 + g)$'dir. Karakteristik 2 değilse ikisi orantılı değildir.
:::

Ad, dual cebirden gelir. $H^*$'ın bir sol integrali, $H$ üzerinde, bütün $f \in H^*$ için $f \lambda = f(1) \lambda$ olan bir $\lambda$ doğrusal formudur. Bu, şu demektir:
$$ \sum h_1 \lambda(h_2) = \lambda(h) 1 \qquad (h \in H) . $$ {#eq:rphf-haar}
$H = K^G$ için $(L_a h)(b) = h(ab)$ yazın. O zaman @eq:rphf-haar, bütün $a \in G$ için $\lambda(L_a h) = \lambda(h)$ olduğunu söyler. Demek ki $\lambda$, $h \mapsto \sum_{g} h(g)$'nin, yani $G$ üzerinde, öteleme altında değişmez olan bir integralin bir katıdır.

Her zaman sıfırdan farklı bir integral var mıdır ve bir çarpan farkıyla tek midir? $\dim H = n$ için tanım, $n$ bilinmeyen sayı için $n^2$ doğrusal denklem verir, dolayısıyla denklemleri saymak yardımcı olmaz. Bir yapı teoremi kullanırız.

## Hopf modülleri

::: definition def:rphf-hopf-module (Hopf modülü)
$H$ bir Hopf cebiri olsun. Bir sağ **Hopf modülü** (Hopf module), hem bir sağ $H$-modülü hem bir sağ $H$-komodülü olan ve aşağıdaki eşitliği sağlayan bir $M$ vektör uzayıdır:
$$ \rho(mh) = \sum m_0 h_1 \otimes m_1 h_2 . $$ {#eq:rphf-hopf-module}
*Kodeğişmezler* uzayı $M^{\mathrm{co}} = \{ m \in M : \rho(m) = m \otimes 1 \}$'dir.
:::

$H$ cebirinin kendisi, çarpımıyla ve $\rho = \Delta$ ile bir Hopf modülüdür. Daha genel olarak bir $U$ vektör uzayı için $U \otimes H$ uzayı, $(u \otimes h) h' = u \otimes hh'$ ve $\rho = 1 \otimes \Delta$ ile bir Hopf modülüdür. Bir cisim üzerindeki, boyutu sonlu olsun ya da olmasın, her $H$ Hopf cebiri için bunlar, izomorfizma farkıyla, bütün Hopf modülleridir.

::: theorem thm:rphf-hopf-modules (Hopf modüllerinin yapısı)
$H$ bir Hopf cebiri, $M$ de $H$ üzerinde bir sağ Hopf modülü olsun. O zaman şu dönüşüm
$$ \Phi \colon M^{\mathrm{co}} \otimes H \to M , \qquad m \otimes h \mapsto mh , $$
hem modüllerin hem komodüllerin bir izomorfizmasıdır.
:::

::: proof
Plan şudur: $S$ yardımıyla $M$'nin kodeğişmezler üzerine bir $P$ izdüşümünü tanımlar ve $\Psi(m) = \sum P(m_0) \otimes m_1$'in $\Phi$'nin tersi olduğunu kontrol ederiz.

*İzdüşüm.* $P(m) = \sum m_0 S(m_1)$ olsun. @eq:rphf-hopf-module ve @thm:hpfm-antipode içindeki $\Delta(S(h)) = \sum S(h_2) \otimes S(h_1)$ gereğince
$$ \rho(P(m)) = \sum m_0 S(m_3) \otimes m_1 S(m_2) = \sum m_0 S(m_1) \otimes 1 = P(m) \otimes 1 . $$
Burada $\sum m_0 \otimes m_1 \otimes m_2 \otimes m_3$ üç koetkinin sonucudur ve ikinci adım, ortada $\sum h_1 S(h_2) = \varepsilon(h) 1$'i kullanır. Demek ki $P(m) \in M^{\mathrm{co}}$'dur ve $\Psi$ bir $M \to M^{\mathrm{co}} \otimes H$ dönüşümüdür.

*Her iki bileşke.* Önce, @fig:rphf-hopf-module içindeki gibi, $\Phi(\Psi(m)) = \sum m_0 S(m_1) m_2 = \sum m_0 \varepsilon(m_1) = m$ olur. Şimdi $m$ kodeğişmez olsun. O zaman $\rho(mh) = \sum m h_1 \otimes h_2$ olur. Demek ki $P(mh) = \sum m h_1 S(h_2) = \varepsilon(h) m$ ve
$$ \Psi(\Phi(m \otimes h)) = \sum P(m h_1) \otimes h_2 = \sum \varepsilon(h_1) m \otimes h_2 = m \otimes h . $$

*Yapı.* $\Phi$ dönüşümü $H$'nin etkisini korur. $\rho(mh) = \sum m h_1 \otimes h_2$ eşitliği, koetkileri koruduğunu söyler.
:::

::: figure fig:rphf-hopf-module {fig=f14-rphf-hopf-module width=0.95}
@thm:rphf-hopf-modules ispatındaki $\Phi \circ \Psi$ bileşkesi. Birinci resimde iki koetki, antipot ve iki etki vardır. Antipot aksiyomu ilmeği kaldırır ve kobirim yasası $M$'nin ipini bırakır.
:::

$M \ne 0$ ise $M^{\mathrm{co}} \ne 0$ olur. $H$ ve $M$'nin boyutu sonlu ise $\dim M = \dim M^{\mathrm{co}} \cdot \dim H$ olur. Bize gereken sayma budur. Boyutu $H$'ninki kadar olan ve kodeğişmezleri integraller olan bir Hopf modülü bulmalıyız.

## Varlık ve biriciklik

::: theorem thm:rphf-integrals (Sonlu boyutlu Hopf cebirlerinin integralleri)
$H$, bir $K$ cismi üzerinde sonlu boyutlu bir Hopf cebiri olsun.

1. $H$'nin sol integralleri boyutu 1 olan bir uzay oluşturur, sağ integralleri de öyle.
2. $S$ antipodu birebir örtendir.
3. $H$ bir [[frobenius-algebra|Frobenius cebiridir]]. $H^*$'ın sıfırdan farklı her $\lambda$ sol integrali, $H$ üzerinde bir Frobenius formudur.
:::

::: proof
*Bir Hopf modülü.* $H^*$ duali, kendi çarpımıyla, $H^*$ cebiri üzerinde bir sol modüldür. @prop:rphf-dual-modules gereğince $H$ üzerinde bir sağ komodüldür ve koetki şununla belirlenir:
$$ f' f = \sum f_0 \, f'(f_1) \qquad (f, f' \in H^*) . $$ {#eq:rphf-dual-coaction}
$H$'yi $H^*$ üzerinde sağdan $(f \cdot h)(y) = f(y S(h))$ ile etki ettiririz. $S$ çarpımları ters çevirdiğinden bu bir etkidir. @eq:rphf-hopf-module eşitliğini kontrol ederiz. Her iki yana $1 \otimes f'$ uygular ve $y \in H$'deki değeri alırız. @eq:rphf-dual-coaction gereğince sol yan $(f' (f \cdot h))(y) = \sum f'(y_1) f(y_2 S(h))$'dir. Sağ yanda $\sum f_0(y S(h_1)) \, f'(f_1 h_2)$ elde ederiz. $f'$'nün yerine $z \mapsto f'(z h_2)$ formu ve $y$'nin yerine $y S(h_1)$ noktası için @eq:rphf-dual-coaction gereğince bu şudur:
$$ \sum f'(y_1 S(h_2) h_3) \, f(y_2 S(h_1)) = \sum f'(y_1) f(y_2 S(h)) . $$
$\Delta(S(h)) = \sum S(h_2) \otimes S(h_1)$'i ve sonra $\sum S(h_2) h_3 = \varepsilon(h_2) 1$'i kullandık. İki yan bütün $f'$ ve $y$ için eşittir, dolayısıyla $H^*$, $H$ üzerinde bir Hopf modülüdür.

*Onun kodeğişmezleri.* $\rho(f) = f \otimes 1$ eşitliği, bütün $f'$ için $f' f = f'(1) f$ olduğunu söyler. $f' \mapsto f'(1)$, $H^*$'ın kobirimi olduğundan, kodeğişmezler $H^*$'ın sol integralleridir. @thm:rphf-hopf-modules gereğince $\dim H^* = \dim (H^*)^{\mathrm{co}} \cdot \dim H$ olur. Demek ki $H^*$'ın sol integrallerinin boyutu 1'dir. Bu, sonlu boyutlu her Hopf cebiri için geçerlidir. Bunu $H$'nin yerine $H^*$'a uygular ve $H^{**} = H$ (@thm:hpfm-dual) olduğunu kullanırız. Demek ki $H$'nin sol integrallerinin boyutu 1'dir.

*Antipot.* $\lambda \neq 0$, $H^*$'ın bir sol integrali olsun. @thm:rphf-hopf-modules gereğince şu dönüşüm
$$ H \to H^* , \qquad h \mapsto \lambda \cdot h = (y \mapsto \lambda(y S(h))) , $$ {#eq:rphf-integral-iso}
birebir örtendir. $S(h) = 0$ ise $\lambda \cdot h = 0$ ve $h = 0$ olur. Demek ki $S$ birebirdir ve $H$'nin boyutu sonlu olduğundan birebir örtendir.

*Geri kalanı.* $t$ bir sol integral ise $S(t) S(h) = S(ht) = \varepsilon(h) S(t) = \varepsilon(S(h)) S(t)$ olur. $S$ örten olduğundan $S(t)$ bir sağ integraldir. Aynı biçimde $S$, sağ integralleri sol integrallere götürür. Demek ki $S$, iki uzay arasında her iki yönde de birebir bir dönüşümdür ve sağ integrallerin boyutu 1'dir. Son olarak @eq:rphf-integral-iso dönüşümü, $S$ ve ardından gelen $a \mapsto (y \mapsto \lambda(ya))$'dır. Demek ki ikinci dönüşüm birebir örtendir. Bu, $\lambda$ formu için @thm:hpfm-frobenius içindeki koşul 2'dir.
:::

$K[G]$ için $\lambda$ formu, @ex:rphf-integrals içindeki madde 2 gereğince, $1$'in katsayısıdır. Bu, @ex:hpfm-frobenius örneğindeki Frobenius formudur. Sweedler cebiri için $\lambda$, $1, g, x, gx$ tabanında $x$'in katsayısıdır. Gerçekten @eq:rphf-haar, $1$ ve $g$ için her iki yanda 0 ile, $x$ için $\Delta(x) = 1 \otimes x + x \otimes g$ olduğundan, $gx$ için ise $\Delta(gx) = g \otimes gx + gx \otimes 1$ olduğundan geçerlidir.

## Kategori ne zaman yarı basittir

::: theorem thm:rphf-maschke (Hopf cebirleri için Maschke teoremi)
$H$, bir $K$ cismi üzerinde sonlu boyutlu bir Hopf cebiri, $t \ne 0$ da bir sol integral olsun. $H$ cebiri, ancak ve ancak $\varepsilon(t) \neq 0$ ise yarı basittir.
:::

::: proof
*Yarı basitlikten $\varepsilon(t) \ne 0$'a.* $\varepsilon$'un $H^+$ çekirdeği bir sol idealdir. $H$, kendi üzerinde yarı basit bir modül olduğundan, $H = H^+ \oplus L$ olan bir $L$ sol ideali vardır. $L$ bir doğrudur ve $\varepsilon$ onun üzerinde 0 değildir. $s \in L$ sıfırdan farklı ve $h \in H$ olsun. O zaman $hs \in L$'dir, dolayısıyla bir $c$ sayısı için $hs = cs$ olur. $\varepsilon$'u uygulayarak $\varepsilon(h) \varepsilon(s) = c \, \varepsilon(s)$ ve $c = \varepsilon(h)$ elde edin. Demek ki $s$ bir sol integraldir ve @thm:rphf-integrals gereğince $t$, $s$'nin bir katıdır. Dolayısıyla $\varepsilon(t) \neq 0$ olur.

*$\varepsilon(t) \ne 0$'dan yarı basitliğe.* $\varepsilon(t) = 1$ varsayabiliriz. Önce, bütün $h \in H$ için
$$ \sum h t_1 \otimes S(t_2) = \sum t_1 \otimes S(t_2) h . $$ {#eq:rphf-casimir}
Gerçekten, $t$ bir integral olduğundan $\sum h_1 t_1 \otimes h_2 t_2 = \varepsilon(h) \sum t_1 \otimes t_2$ olur. Bunu $h$'nin yerine $h_1$ için kullanırız:
$$ \sum h t_1 \otimes S(t_2) = \sum h_1 t_1 \otimes S(t_2) S(h_2) h_3 = \sum h_1 t_1 \otimes S(h_2 t_2) h_3 = \sum t_1 \otimes S(t_2) h . $$
Şimdi $M$ herhangi bir sol $H$-modülü, $N$ bir alt modül ve $\pi \colon M \to N$ bir doğrusal izdüşüm olsun. Şöyle tanımlayalım:
$$ \bar{\pi}(m) = \sum t_1 \, \pi(S(t_2) m) . $$ {#eq:rphf-average}
@eq:rphf-casimir gereğince $h \bar{\pi}(m) = \bar{\pi}(hm)$ olur. Değerler $N$'nin içindedir. $n \in N$ için $S(t_2) n \in N$'dir, dolayısıyla $\bar{\pi}(n) = \sum t_1 S(t_2) n = \varepsilon(t) n = n$ olur. Dolayısıyla modül olarak $M = N \oplus \ker \bar{\pi}$ olur. Her modülün her alt modülünün bir tümleyeni vardır, dolayısıyla $H$ yarı basittir (@thm:ssm-equivalent).
:::

$H = K[G]$ olsun. $|G|$, $K$ içinde 0 değilse $t = \frac{1}{|G|} \sum_g g$ alın. O zaman @eq:rphf-average, @eq:msk-average-projection içindeki $\frac{1}{|G|} \sum_g g \pi g^{-1}$ ortalamasıdır. $\varepsilon(\sum_g g) = |G|$ olduğundan @thm:msk-maschke teoremini karşıtıyla birlikte elde ederiz: $K[G]$, ancak ve ancak $K$'nin karakteristiği $|G|$'yi bölmüyorsa yarı basittir. $K^G$ için $\delta_1$ integralinde $\varepsilon(\delta_1) = 1$'dir, dolayısıyla $K^G$ her cisim üzerinde yarı basittir. Sweedler cebiri için $\varepsilon(x + gx) = 0$'dır. Demek ki yarı basit değildir. Örneğin @ex:rphf-sweedler-modules içindeki $P$ modülünde $e_1$'in doğrusunun tümleyeni yoktur, çünkü $x$, bu doğrunun dışındaki her vektörü $e_1$'in sıfırdan farklı bir katına gönderir.

$S$'nin mertebesi nedir? Taft cebirleri için $2n$'dir (@thm:hpfm-taft), dolayısıyla büyük olabilir. İki sonucu ispatsız ifade ediyoruz. Radford, sonlu boyutlu her Hopf cebiri için $S$'nin mertebesinin sonlu olduğunu ispatladı [@radford1976]. Larson ve Radford, $H$ yarı basit ve $K$'nin karakteristiği 0 ise $S^2 = 1$ olduğunu ispatladı. Bir makale o zaman $H^*$'ın da yarı basit olduğunu [@larsonradford1988b], öbürü ise hem $H$ hem $H^*$ yarı basitse $S^2 = 1$ olduğunu gösterir [@larsonradford1988]. Bu durumda @prop:rphf-dual, sonlu boyutlu bütün modüller için alışılmış dönüşümle $V \cong V^{**}$ verir.

::: check chk:rphf-integrals
1. Değişmeli bir Hopf cebirinin bir sol integrali neden aynı zamanda bir sağ integraldir?
2. $(a \otimes b) h = \sum a h_1 \otimes b h_2$ ve $\rho = 1 \otimes \Delta$ ile $H \otimes H$ uzayı bir Hopf modülüdür. Kodeğişmezlerini ve $\Phi$ dönüşümünü bulun. @thm:hpfm-shear içindeki kayma dönüşümüyle karşılaştırın.
3. $K^G$ üzerinde bir modül, $G$-dereceli bir $M$ uzayıdır. $t = \delta_1$ ile @eq:rphf-average, $M$'nin bir $\pi$ doğrusal izdüşümüne ne yapar?
:::

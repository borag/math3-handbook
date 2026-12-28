---
title: "Sabit katsayılar"
source: content/N11-elliptic-equations/06-schauder-estimates/04-esc-decay.md
source_hash: "c4ef83d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yuvarlar üzerinde azalma

$A_0$, $A_0 \xi \cdot \xi \ge a_0 |\xi|^2$ ve $|A_0 \xi| \le a_1 |\xi|$ olan sabit bir matris olsun. $-\operatorname{div}(A_0 \nabla v) = 0$'ın bir çözümü pürüzsüzdür. Demek ki küçük bir yuvarda neredeyse sabittir. Bir sonraki lemma bunu salınım integralleriyle söyler.

::: lemma lem:esc-decay (Sabit katsayılar için azalma)
$v \in L^2(B_R)$, her $\rho < R$ için $H^1(B_\rho)$'da ve $B_\rho$'da $-\operatorname{div}(A_0 \nabla v) = 0$'ın bir zayıf çözümü olsun. O zaman $0 < r \le R$ için
$$ \int_{B_r} v^2 \, dx \le C \Big( \frac rR \Big)^n \int_{B_R} v^2 \, dx , \qquad J(v, B_r) \le C \Big( \frac rR \Big)^{n+2} J(v, B_R) . $$ {#eq:esc-decay}
$C$ sabiti yalnızca $n$, $a_0$ ve $a_1$'e bağlıdır.
:::

::: proof
$v(Rx)$ fonksiyonu aynı $A_0$'lı bir denklemi sağlar, dolayısıyla $R = 1$ olsun. $r > \frac12$ için eşitsizlikler $C = 2^{n+2}$ ile geçerlidir, çünkü integraller yarıçapla artar. $r \le \frac12$ olsun.

@thm:edq-interior-smooth gereğince $v$, $B_1$'de pürüzsüzdür. $A_0$ sabit olduğundan bütün $\partial^\alpha v$ türevleri aynı denklemi sağlar. Eşit aralıklı $1 > \rho_0 > \rho_1 > \dots > \rho_k = \frac12$ yarıçaplarını alın ve @prop:edq-caccioppoli önermesini $v$ için, onun birinci türevleri için ve böyle devam ederek kullanın. Her adım, daha küçük bir yuvar üzerinde, bir türevi daha $L^2$'de sınırlar. Demek ki yalnızca $n$, $k$, $a_0$ ve $a_1$'e bağlı bir sabitle $\lVert v \rVert_{H^k(B_{1/2})} \le C \lVert v \rVert_{L^2(B_1)}$'dir. $k > \frac n2 + 1$ için @thm:esm-embedding teoreminin 3. maddesi şunu verir:
$$ \sup_{B_{1/2}} \big( |v| + |\nabla v| \big) \le C \lVert v \rVert_{L^2(B_1)} . $$ {#eq:esc-smooth-bound}
$\int_{B_r} v^2 \, dx \le \omega_n r^n \sup_{B_{1/2}} v^2$ olduğundan @eq:esc-decay içindeki birinci eşitsizlik çıkar. İkincisi için @eq:esc-smooth-bound eşitsizliğini $v - m$'ye uygulayın; burada $m$, $v$'nin $B_1$ üzerindeki ortalamasıdır. Bu da bir çözümdür. @eq:esc-oscillation-rules içindeki birinci kural gereğince
$$ J(v, B_r) \le \int_{B_r} |v - v(0)|^2 \, dx \le \omega_n r^n \cdot r^2 \sup_{B_{1/2}} |\nabla v|^2 \le C r^{n+2} \int_{B_1} |v - m|^2 \, dx . $$
:::

$v$, $H^1(B_R)$'de bir çözümse her $\partial_i v$, $L^2(B_R)$'de bir çözümdür. Demek ki lemma, $v^2$ ve $J(v, \cdot)$'nin yerine $|\nabla v|^2$ ve $J(\nabla v, \cdot)$ konarak, $\nabla v$'nin bileşenleri için de geçerlidir. Harmonik fonksiyonlar için @eq:esc-decay, ortalama değerlerle ve en iyi sabitlerle ispatlanabilir (@exr:esc-harmonic-decay).

## Karşılaştırma

Şimdi $w$, matrisi aynı olan ve bir sağ tarafı bulunan bir denklemi çözsün. Her yuvarda $w$'yi, homojen denklemin bir çözümüne ve küre üzerinde $0$ olan bir kalana ayırırız.

::: lemma lem:esc-comparison (Homojen denklemle karşılaştırma)
$R > 0$ olmak üzere $g \in L^2(B_R)$ ve değerleri $\mathbb{R}^n$'de olan $F \in L^2(B_R)$ olsun. $w \in H^1(B_R)$, $B_R$'de $-\operatorname{div}(A_0 \nabla w) = g - \operatorname{div} F$'nin bir zayıf çözümü olsun, yani
$$ \int_{B_R} A_0 \nabla w \cdot \nabla \varphi \, dx = \int_{B_R} (g \varphi + F \cdot \nabla \varphi) \, dx \qquad \text{şunların hepsi için: } \varphi \in H_0^1(B_R) . $$ {#eq:esc-divergence-source}
O zaman $0 < r \le R$ için, yalnızca $n$, $a_0$ ve $a_1$'e bağlı bir $C$ sabitiyle,
$$ J(\nabla w, B_r) \le C \Big( \frac rR \Big)^{n+2} J(\nabla w, B_R) + C \, J(F, B_R) + C R^2 \int_{B_R} g^2 \, dx , $$ {#eq:esc-comparison}
$$ \int_{B_r} |\nabla w|^2 \, dx \le C \Big( \frac rR \Big)^n \int_{B_R} |\nabla w|^2 \, dx + C \, J(F, B_R) + C R^2 \int_{B_R} g^2 \, dx . $$ {#eq:esc-comparison-size}
:::

::: proof
@thm:ewk-existence gereğince $-\operatorname{div}(A_0 \nabla z) = g - \operatorname{div} F$ olan bir $z \in H_0^1(B_R)$ vardır. O zaman $v = w - z$ homojen denklemi çözer. $F_{B_R}$, $F$'nin ortalaması olsun. $\varphi \in H_0^1(B_R)$ için $F_{B_R} \cdot \nabla \varphi$'nin integrali $0$'dır. Demek ki $z$ ile test etmek şunu verir:
$$ a_0 \int_{B_R} |\nabla z|^2 \, dx \le \int_{B_R} |F - F_{B_R}| \, |\nabla z| \, dx + \int_{B_R} |g| \, |z| \, dx . $$
Poincaré eşitsizliği @prop:psv-poincare gereğince $\lVert z \rVert_{L^2(B_R)} \le 2R \lVert \nabla z \rVert_{L^2(B_R)}$'dir. Buradan $\int_{B_R} |\nabla z|^2 \, dx \le C J(F, B_R) + C R^2 \int_{B_R} g^2 \, dx$ çıkar.

@eq:esc-oscillation-rules kuralları ve $\nabla v$ için @lem:esc-decay gereğince
$$ J(\nabla w, B_r) \le 2 J(\nabla v, B_r) + 2 \int_{B_r} |\nabla z|^2 \, dx \le C \Big( \frac rR \Big)^{n+2} J(\nabla v, B_R) + 2 \int_{B_R} |\nabla z|^2 \, dx , $$
ve $J(\nabla v, B_R) \le 2 J(\nabla w, B_R) + 2 \int_{B_R} |\nabla z|^2 \, dx$'tir. Bu, @eq:esc-comparison eşitsizliğidir. @eq:esc-comparison-size eşitsizliğinin ispatı, $J(\nabla v, \cdot)$'nin yerine $\int |\nabla v|^2 \, dx$ konarak, aynıdır.
:::

Yuvar küçülünce birinci terim küçük olur. Öteki terimler $\frac rR$ çarpanını içermez, ama $R$ küçükse küçüktürler. Ölçekler üzerinden bir toplam ikisini bir araya getirmelidir.

## Yineleme lemması

::: lemma lem:esc-iteration (Ölçekler üzerinde yineleme)
$0 < b < a$ ve $A \ge 1$ olsun. Yalnızca $A$, $a$ ve $b$'ye bağlı, şu özelliği olan $\varepsilon_0 > 0$ ve $C$ sabitleri vardır. $\varphi \colon (0, R_0] \to [0, \infty)$ artan olsun, $B \ge 0$ ve $0 \le \varepsilon \le \varepsilon_0$ olsun ve şu koşul sağlansın:
$$ \varphi(r) \le A \Big( \Big( \frac rR \Big)^a + \varepsilon \Big) \varphi(R) + B R^b \qquad \text{şunların hepsi için: } 0 < r \le R \le R_0 . $$ {#eq:esc-iteration-hypothesis}
O zaman
$$ \varphi(r) \le C \Big( \Big( \frac rR \Big)^b \varphi(R) + B r^b \Big) \qquad \text{şunların hepsi için: } 0 < r \le R \le R_0 . $$ {#eq:esc-iteration}
:::

Kazanç son terimdedir: $R^b$, $r^b$ olmuştur. Birinci terimin üssü artık $b$'dir ve bu, göze alabileceğimiz bir kayıptır. @fig:esc-iteration değerleri logaritmik bir ölçekte gösteriyor.

::: figure fig:esc-iteration {fig=n11-esc-iteration width=0.85}
$a = 2$, $b = 1$, $A = 1$, $B = 1$, $\varepsilon = 0$ ve $\theta = \frac14$ için, $\theta^k$ yarıçaplarında, logaritmik ölçeklerde yineleme. Noktalar, $\varphi(1) = 4$ ise indirgeme bağıntısının izin verdiği en büyük değerlerdir. Kesikli doğrunun eğimi $2$, noktalı doğrununki $1$'dir. Sonunda noktalar noktalı doğruyu izler.
:::

::: proof
$c = \frac{a+b}{2}$ olsun. $2A \theta^a \le \theta^c$ olan bir $\theta \in (0, 1)$ seçin ve $\varepsilon_0 = \theta^a$ olsun. $R \le R_0$ için, $r = \theta R$ ile varsayım şunu verir:
$$ \varphi(\theta R) \le 2A \theta^a \varphi(R) + B R^b \le \theta^c \varphi(R) + B R^b . $$
Bunu $R$, $\theta R$, $\theta^2 R$ ve böyle devam ederek kullanın. Tümevarımla
$$ \varphi(\theta^k R) \le \theta^{kc} \varphi(R) + B R^b \theta^{(k-1)b} \sum_{j=0}^{k-1} \theta^{j(c - b)} \le \theta^{kb} \varphi(R) + \frac{\theta^{-b}}{1 - \theta^{c-b}} \, B \, (\theta^k R)^b . $$
$0 < r \le R$ için $\theta^{k+1} R < r \le \theta^k R$ olan bir $k \ge 0$ alın. O zaman $\varphi(r) \le \varphi(\theta^k R)$ ve $\theta^k R < r / \theta$'dır. Bu, @eq:esc-iteration eşitsizliğini verir.
:::

::: example ex:esc-iteration-numbers (Sayılarla bir indirgeme bağıntısı)
$(0, 1]$ üzerinde $\varphi(r) \le \big( \frac rR \big)^2 \varphi(R) + R$ olsun, dolayısıyla $a = 2$, $b = 1$, $A = B = 1$ ve $\varepsilon = 0$'dır. $\theta = \frac14$ ile $y_k = 4^k \varphi(4^{-k})$ değerleri şunu sağlar:
$$ y_{k+1} \le 4^{k+1} \Big( \frac{1}{16} \, \varphi(4^{-k}) + 4^{-k} \Big) = \frac14 \, y_k + 4 . $$
Sabit nokta $\frac{16}{3}$'tür. Demek ki $\varphi(4^{-k}) \le \big( \frac{16}{3} + 4^{-k} \varphi(1) \big) 4^{-k}$'dır. Başlangıç değeri unutulur ve $\varphi$ en çok $r$'nin bir katıdır.

$b = a$ ise aynı hesap $y_{k+1} \le y_k + C$ verir. O zaman $\varphi(r) \le C r^a (1 + |\log r|)$'dir ve logaritma geri gelmiştir. Bu bölümde $\gamma < 1$ olmasının nedeni, kesin $b < a$ eşitsizliğidir: $a = n + 2$ ve $b = n + 2\gamma$'yı kullanacağız.
:::

::: check chk:esc-decay
1. Düzlemde $v = x_1$ için ve $v = x_1^2 - x_2^2$ için $J(v, B_r)$'yi bulun. Hangisi @eq:esc-decay içindeki $n + 2$ üssünün en iyisi olduğunu gösterir?
2. @lem:esc-comparison lemmasının ispatında $F$'nin ortalamasını neden çıkarabiliriz?
3. $B = 0$ ve $\varepsilon = \frac{1}{10 A}$ ile @eq:esc-iteration-hypothesis varsayımı: her $A \ge 1$ için $\varphi(r) \to 0$ çıkar mı?
4. $A_0$ simetrik değilse @lem:esc-decay geçerli midir?
:::

---
title: Riesz temsil teoremi
source: content/N6-measure/12-riesz-representation/04-rmk-theorem.md
source_hash: "c1598095"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: theorem thm:rmk-riesz (Pozitif fonksiyoneller için Riesz temsil teoremi)
$\Lambda$, $C_c(X)$ üzerinde pozitif bir doğrusal fonksiyonel olsun. $X$ üzerinde şu koşulu sağlayan tek bir $\mu$ Radon ölçüsü vardır:
$$ \Lambda f = \int f \, d\mu \qquad \text{şu fonksiyonların her biri için: } f \in C_c(X) . $$
$U$ açık ve $K$ kompakt olmak üzere $\mu$ şunları sağlar:
$$ \mu(U) = \sup \{ \Lambda f : f \prec U \} , \qquad \mu(K) = \inf \{ \Lambda f : K \prec f \} . $$ {#eq:rmk-formulas}
:::

Riesz, Markov ve Kakutani'nin adlarıyla da anılan bu teoreme **pozitif fonksiyoneller için Riesz temsil teoremi** (Riesz representation theorem for positive functionals) denir. Formüller $\mu$'nün nasıl bulunacağını söyler. @fig:rmk-opening içindeki resimde $t_h \prec (1, 2)$ olan $t_h$ çadırları, $\mu((1, 2))$ değerine artarak yakınsayan $\Lambda t_h$ değerlerini verir. $[1, 2] \prec T_h$ olan $T_h$ çadırları ise $\mu([1, 2])$ değerine azalarak yakınsayan değerler verir.

::: proof
Teklik. $\mu$, $C_c(X)$ üzerinde $\Lambda f = \int f \, d\mu$ eşitliğini sağlayan bir Radon ölçüsü olsun. $f \prec U$ ise $f \le \mathbf{1}_U$ olur, dolayısıyla $\Lambda f \le \mu(U)$ bulunur. $K \subseteq U$ kompaktsa @thm:rmk-urysohn-lch gereğince $K \prec f \prec U$ olan bir $f$ vardır ve $\Lambda f \ge \mu(K)$ olur. $U$ üzerindeki içten düzenlilik şimdi @eq:rmk-formulas eşitliğinin ilk formülünü verir. Böylece $\Lambda$, $\mu$'yü açık kümelerde belirler. Dıştan düzenlilik sayesinde de bütün Borel kümelerinde belirler.

Varlık. Açık $U$ için $\mu(U)$ değerini @eq:rmk-formulas ile tanımlayın. $U \subseteq V$ ise $f \prec U$ olması $f \prec V$ olmasını gerektirir, dolayısıyla $\mu(U) \le \mu(V)$ olur. Her $E \subseteq X$ kümesi için şunu tanımlayın:
$$ \mu^*(E) = \inf \{ \mu(U) : U \supseteq E, \ U \text{ açık} \} . $$
O zaman açık kümelerde $\mu^* = \mu$ olur. Beş iddiayı ispatlıyoruz.

(1) $\mu^*$ bir dış ölçüdür. $f \prec \varnothing$ yalnızca $f = 0$ için doğrudur, dolayısıyla $\mu^*(\varnothing) = 0$ olur ve $\mu^*$ monotondur. $U_j$ açık kümeler olmak üzere $U = \bigcup_j U_j$ ve $f \prec U$ olsun. Sonlu sayıda $U_j$, kompakt $\operatorname{supp} f$ kümesini örter, bunlar $U_1, \dots, U_n$ olsun. @prop:rmk-partition-unity, $\operatorname{supp} f$ üzerinde $\sum_j h_j = 1$ olacak şekilde $h_j \prec U_j$ fonksiyonlarını verir. O zaman $f = \sum_j f h_j$ ve $f h_j \prec U_j$ olur, dolayısıyla $\Lambda f = \sum_j \Lambda(f h_j) \le \sum_j \mu(U_j)$ bulunur. Buradan $\mu(U) \le \sum_j \mu(U_j)$ çıkar. Herhangi $E_j$ kümeleri için $\mu(U_j) \le \mu^*(E_j) + \varepsilon 2^{-j}$ olan açık $U_j \supseteq E_j$ kümelerini seçin. O zaman $\mu^*(\bigcup_j E_j) \le \sum_j \mu^*(E_j) + \varepsilon$ olur.

(2) Açık kümeler Carathéodory anlamında ölçülebilirdir. $V$ açık olsun. $\mu^*(E) < \infty$ iken $\mu^*(E) \ge \mu^*(E \cap V) + \mu^*(E \setminus V)$ olduğunu gösteriyoruz. Önce $E = U$ açık olsun. $\Lambda f > \mu(U \cap V) - \varepsilon$ olan bir $f \prec U \cap V$ alın, sonra $\Lambda g > \mu(U \setminus \operatorname{supp} f) - \varepsilon$ olan bir $g \prec U \setminus \operatorname{supp} f$ alın. $f$ ve $g$'nin destekleri ayrıktır, dolayısıyla $f + g \prec U$ olur ve şu sağlanır:
$$ \mu(U) \ge \Lambda f + \Lambda g > \mu(U \cap V) + \mu^*(U \setminus V) - 2 \varepsilon , $$
çünkü $U \setminus V \subseteq U \setminus \operatorname{supp} f$ sağlanır. Genel bir $E$ için $\mu(U) < \mu^*(E) + \varepsilon$ olan açık bir $U \supseteq E$ alın ve $U$ için yapılan durumu uygulayın. @thm:omeas-caratheodory gereğince $\mu^*$, açık kümeleri ve dolayısıyla Borel kümelerini içeren bir $\sigma$-cebir üzerinde bir ölçüdür. $\mu$, bunun $\mathcal{B}(X)$ üzerindeki kısıtlaması olsun. Tanımı gereği dıştan düzenlidir.

(3) @eq:rmk-formulas eşitliğinin ikinci formülü geçerlidir, dolayısıyla $\mu(K) < \infty$ olur. $K \prec f$ ve $0 < \varepsilon < 1$ olsun. $U_\varepsilon = \{f > 1 - \varepsilon\}$ açık kümesi $K$'yi içerir. $g \prec U_\varepsilon$ ise $g \le f/(1 - \varepsilon)$ olur, dolayısıyla $\mu(K) \le \mu(U_\varepsilon) \le \Lambda f/(1 - \varepsilon)$ bulunur. $\varepsilon \to 0$ olsun. Tersine, açık bir $U \supseteq K$ için $K \prec f \prec U$ olan bir $f$ alın. O zaman $\Lambda f \le \mu(U)$ olur ve dıştan düzenlilik infimumu verir.

(4) $\mu$ açık kümelerde içten düzenlidir. $c < \mu(U)$ olsun ve $\Lambda f > c$ olan bir $f \prec U$ alın. $K = \operatorname{supp} f$ olsun. Her açık $V \supseteq K$ için $f \prec V$ olur, dolayısıyla $\Lambda f \le \mu(V)$ bulunur. Dıştan düzenlilikten $\mu(K) \ge \Lambda f > c$ çıkar. Böylece $\mu$ bir Radon ölçüsüdür.

(5) $\Lambda f = \int f \, d\mu$. İki taraf da doğrusaldır ve $f = f^+ - f^-$ ile $f^\pm \in C_c(X)$ sağlanır. Bu yüzden $0 \le f \le 1$ alabiliriz. $N \ge 1$ sabit olsun. $K_0 = \operatorname{supp} f$, $j = 1, \dots, N$ için $K_j = \{f \ge j/N\}$ olsun ve şu fonksiyonları tanımlayın:
$$ f_j = \min\Big( \max\Big( f - \frac{j - 1}{N}, 0 \Big), \frac1N \Big) , \qquad j = 1, \dots, N . $$
O zaman $f = f_1 + \dots + f_N$ olur, $N f_j$ fonksiyonu $K_j$ üzerinde $1$'dir ve desteği $K_{j-1}$ içinde kalır. Dolayısıyla $K_j \prec N f_j$ olur ve $K_{j-1}$'i içeren her açık $U$ için $N f_j \prec U$ sağlanır. (3) ve dıştan düzenlilik gereğince $\mu(K_j) \le N \Lambda f_j \le \mu(K_{j-1})$ olur. Aynı sınırlar $N \int f_j \, d\mu$ için de geçerlidir, çünkü $\mathbf{1}_{K_j} \le N f_j \le \mathbf{1}_{K_{j-1}}$ sağlanır. $j$ üzerinden toplayın: hem $\Lambda f$ hem de $\int f \, d\mu$, $\frac1N \sum_{j=1}^{N} \mu(K_j)$ ile $\frac1N \sum_{j=0}^{N-1} \mu(K_j)$ arasındadır. Böylece $|\Lambda f - \int f \, d\mu| \le (\mu(K_0) - \mu(K_N))/N \le \mu(\operatorname{supp} f)/N$ bulunur. $N \to \infty$ olsun.
:::

@fig:rmk-construction içindeki resim, $\mu(U)$ değerine aşağıdan yaklaşan $f \prec U$ fonksiyonlarını gösterir.

::: figure fig:rmk-construction {fig=n6-rmk-construction width=0.95}
$U = (0, 1) \cup (1.5, 3)$ açık kümesi (boyalı) ve $\Lambda f = \int f \, dx$. $U$'nun her $(a, b)$ aralığında $f_r$ fonksiyonu $[a + r, b - r]$ dışında $0$, $[a + 2r, b - 2r]$ üzerinde $1$ ve arada doğrusaldır, dolayısıyla $f_r \prec U$ olur. $r = 0.1, 0.05, 0.02$ için çizilmiştir ve $\Lambda f_r = 2.5 - 6r = 1.9, 2.2, 2.38$ olur. Bu değerler $\mu(U) = 2.5$ değerine artarak yakınsar.
:::

Bir program olarak verilen $C_c(\mathbb{R})$ üzerindeki bir fonksiyonel için @fig:rmk-opening içindeki çadırlar, bir aralığın ölçüsü için sınırlar verir.

::: algorithm alg:rmk-measure (Bir aralığın ölçüsü için sınırlar)
1. girdi: $C_c(\mathbb{R})$ üzerinde pozitif bir $\Lambda$ fonksiyoneli, bir $[a, b]$ aralığı ve $4h < b - a$ olan $h$ genişlikleri
2. her $h$ genişliği için:
3. | $t_h$, $[a + h, b - h]$ dışında $0$, $[a + 2h, b - 2h]$ üzerinde $1$ ve arada doğrusal olsun
4. | $T_h$, $[a, b]$ üzerinde $1$, $(a - h, b + h)$ dışında $0$ ve arada doğrusal olsun
5. | $\Lambda t_h \le \mu((a, b))$ ve $\mu([a, b]) \le \Lambda T_h$ sınırlarını kaydedin
6. kaydedilen sınırları döndürün
:::

```go file=examples/N6/riesz/riesz.go region=bounds
for _, h := range hs {
    lower = append(lower, L(InnerTent(a, b, h)))
    upper = append(upper, L(OuterTent(a, b, h)))
}
return lower, upper
```

$t_h \prec (a, b)$ ve $[a, b] \prec T_h$ olduğundan sınırlar @eq:rmk-formulas gereğince geçerlidir. $h$ azaldıkça $t_h$, $\mathbf{1}_{(a, b)}$ fonksiyonuna artarak, $T_h$ ise $\mathbf{1}_{[a, b]}$ fonksiyonuna azalarak yakınsar. Monoton ve baskın yakınsaklık teoremleri gereğince sınırlar $\mu((a, b))$ ve $\mu([a, b])$ değerlerine yakınsar. Go testleri @fig:rmk-opening içindeki $1 - 3h$ ve $\frac32 + h$ değerlerini $10^{-9}$ hassasiyetle kontrol eder.

::: check chk:rmk-theorem
1. $C_c(\mathbb{R})$ üzerinde $\Lambda f = f(0)$ olsun. @eq:rmk-formulas eşitliğinden $\mu((-1, 1))$ ve $\mu((0, 1))$ değerlerini bulun.
2. \(2) iddiasında $f + g \le 1$ neden doğrudur?
3. $C_c(\mathbb{R})$ üzerinde $\Lambda f = \int f \, dx$, $f(x) = \max(0, 1 - |x|)$ ve (5) iddiasında $N = 2$ alın. $K_0$, $K_1$, $K_2$ kümelerini ve $\Lambda f$ için iki sınırı bulun.
:::

---
title: "Pürüzsüz çekirdekler"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/04-hske-smooth.md
source_hash: "0ead20f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V$ integral alma operatörü için $s_n(V) = \frac{1}{(n - \frac12) \pi}$'dir, dolayısıyla $V$, $n$ numaralı yönü yaklaşık $\frac{1}{\pi n}$ çarpanıyla küçültür. Bir çekirdeğin $x$'e göre $r$ türevi varsa operatörünü $r$ tane $V$ çarpanıyla yazabiliriz. Demek ki her türev bir $\frac1n$ çarpanı verir.

::: theorem thm:hske-smooth (Pürüzsüz çekirdeklerin tekil değerleri) {lean="none: the library has no singular values of integral operators"}
$r \ge 0$ bir tam sayı, $k \in L^2([0, 1] \times I)$ ve $K \colon L^2(I) \to L^2[0, 1]$, çekirdeği $k$ olan operatör olsun. $r \ge 1$ için, şu özelliği taşıyan bir $d \in L^2([0, 1] \times I)$ fonksiyonunun var olduğunu varsayın. Hemen her $y$ için $x \mapsto k(x, y)$ fonksiyonunun $[0, 1]$ üzerinde $r - 1$ sürekli türevi vardır, bunların sonuncusu mutlak süreklidir ve onun türevi hemen her $x$ için $d(x, y)$'dir. $r = 0$ için $d = k$ olsun. O zaman şunlar geçerlidir:
$$ n^{r + 1/2} \, s_n(K) \to 0 \qquad (n \to \infty) , $$ {#eq:hske-smooth-rate}
$$ s_{(r+1)n}(K) \le \Big( \frac{2}{\pi n} \Big)^r \frac{\lVert d \rVert}{\sqrt n} \qquad (n \ge 1) . $$ {#eq:hske-smooth-bound}
:::

$d$ için $\frac{\partial^r k}{\partial x^r}$ yazar ve bu türevin $L^2$'de olduğunu söyleriz. $k$'nin $x$'e göre $r$. mertebeye kadar sürekli türevleri varsa koşul sağlanır. Koşul, $r - 1$. mertebeden türevde köşelere de izin verir.

::: proof
$P$'nin rankı en çok $r$ ve $D$'nin çekirdeği $d$ olmak üzere $K = P + V^r D$ olduğunu gösteririz. Sonra @lem:hske-approximation-numbers lemmasını kullanırız.

*Adım 1: çarpanlara ayırma.* $r = 0$ için $P = 0$ ve $D = K$ alın. $r \ge 1$ olsun. @prop:bop-volterra-powers gereğince $V^r D$ operatörünün çekirdeği şudur:
$$ h(x, y) = \int_0^x \frac{(x - t)^{r - 1}}{(r - 1)!} \, d(t, y) \, dt , $$
çünkü Fubini teoremi $V^r D f$'de integrallerin sırasını değiştirmemize izin verir. Bu çekirdek $L^2([0, 1] \times I)$'dadır. Hemen her $y$ için, kalanı integral biçiminde olan Taylor formülü şunu söyler:
$$ k(x, y) = \sum_{j=0}^{r-1} \frac{1}{j!} \, \frac{\partial^j k}{\partial x^j}(0, y) \, x^j + h(x, y) \qquad \text{şunların hepsi için: } x \in [0, 1] . $$
Formül, mutlak sürekli fonksiyonlar için temel teorem gereğince (@thm:ldiff-ftc), $r$ kez integral alarak çıkar. Demek ki hemen her $y$ için $p(\cdot, y) = k(\cdot, y) - h(\cdot, y)$ fonksiyonu, derecesi $r$'den küçük bir polinomdur. $p$'nin, katsayıları $L^2(I)$'da olan dejenere bir çekirdek olduğunu göstermeliyiz. $\varphi_0, \dots, \varphi_{r-1}$, $L^2[0, 1]$ içinde derecesi $r$'den küçük polinomların bir ortonormal tabanını oluşturan polinomlar ve $a_j(y) = \int_0^1 \overline{\varphi_j(x)} \, p(x, y) \, dx$ olsun. $p \in L^2([0, 1] \times I)$ olduğundan Fubini teoremi $a_j$'nin ölçülebilir olduğunu söyler ve $|a_j(y)| \le \lVert p(\cdot, y) \rVert$, $a_j \in L^2(I)$ olduğunu gösterir. Hemen her $y$ için, bütün $x$'ler için $p(x, y) = \sum_{j < r} a_j(y) \varphi_j(x)$'tir. Demek ki çekirdeği $p$ olan $P$ operatörünün rankı en çok $r$'dir ve $K = P + V^r D$'dir.

*Adım 2: sayma.* $P$ operatörü için $s_{r+1}(P) = 0$'dır. Demek ki @lem:hske-approximation-numbers lemmasının 2. maddesi, $m = r$ ile, $j \ge 1$ için $s_{r + j}(K) \le s_j(V^r D)$ verir. Lemmanın 3. maddesini, her seferinde $m = n - 1$ ile, $r$ kez kullanır ve şunu elde ederiz:
$$ s_{(r+1)n}(K) \le s_{(r+1)(n - 1) + 1}(V^r D) \le s_n(V)^r \, s_n(D) \le \Big( \frac{2}{\pi n} \Big)^r s_n(D) . $$ {#eq:hske-count}
Burada $(r + 1) n = r + (r + 1)(n - 1) + 1$ ve $s_n(V) = \frac{1}{(n - \frac12) \pi} \le \frac{2}{\pi n}$'dir.

*Adım 3: son yarım kuvvet.* @prop:hske-kernel-expansion gereğince $\sum s_n(D)^2 = \lVert d \rVert^2 < \infty$'dur. Tekil değerler azaldığından $n \, s_n(D)^2 \le \sum_{j \le n} s_j(D)^2 \le \lVert d \rVert^2$ olur ve @eq:hske-smooth-bound buradan çıkar. En az $\frac n2$ tane $j$ tam sayısı $\frac n2 < j \le n$ koşulunu sağlar. Demek ki şu geçerlidir:
$$ \frac n2 \, s_n(D)^2 \le \sum_{n/2 < j \le n} s_j(D)^2 \to 0 . $$
Bu, $\varepsilon_n = \sqrt n \, s_n(D) \to 0$ demektir. $m \ge r + 1$ için $(r + 1) n \le m < (r + 1)(n + 1) \le 2 (r + 1) n$ olan $n$'yi alın. O zaman, yalnızca $r$'ye bağlı bir $C_r$ sabitiyle,
$$ m^{r + 1/2} s_m(K) \le \big( 2 (r + 1) n \big)^{r + 1/2} \Big( \frac{2}{\pi n} \Big)^r \frac{\varepsilon_n}{\sqrt n} = C_r \, \varepsilon_n $$
olur. Demek ki $m^{r + 1/2} s_m(K) \to 0$'dır.
:::

Lemmanın 4. maddesi gereğince $s_n(K) = s_n(K^*)$'dır. Demek ki çekirdeğin iki değişkeninden birine göre pürüzsüz olması yeter ve daha iyi olanı seçebiliriz. Öteki değişkene göre pürüzlü olabilir.

::: example ex:hske-powers (Bir türevinde sıçrama olan çekirdekler)
$r \ge 0$ için $[0, 1]^2$ üzerinde $y < x$ ise $k(x, y) = \frac{(x - y)^r}{r!}$ ve $y > x$ ise $k(x, y) = 0$ olsun. Bu, $V^{r+1}$'in çekirdeğidir. $x$'e göre $r$. mertebeden türevi $V$'nin çekirdeğidir ve bunun $x = y$'de bir sıçraması vardır. Teorem $n^{r + 1/2} s_n \to 0$ verir. Hesaplanan tekil değerler daha hızlı azalır.

| $n$ | 1 | 2 | 4 | 8 | 16 |
| --- | --- | --- | --- | --- | --- |
| $r = 0$ | 0.6366 | 0.2122 | 0.09095 | 0.04244 | 0.02054 |
| $r = 1$ | 0.2844 | 0.04538 | 0.00827 | 0.00180 | 0.000422 |
| $r = 2$ | 0.0908 | 0.00903 | 0.000752 | 0.0000764 | 0.00000866 |
| $r = 1$ için $(\pi n)^2 s_n$ | 2.807 | 1.792 | 1.306 | 1.138 | 1.066 |
| $r = 2$ için $(\pi n)^3 s_n$ | 2.816 | 2.239 | 1.493 | 1.214 | 1.100 |

Son iki satır 1'e gider. Bu, $a = b = 1$ ile, aşağıdaki @eq:hske-jump limitidir. Demek ki büyük $n$ için $s_n \approx (\pi n)^{-r-1}$'dir. Sayıları teoremin verdiği hızla @fig:hske-smooth karşılaştırır.
:::

::: figure fig:hske-smooth {fig=n24-hske-smooth width=0.8}
@ex:hske-powers içindeki çekirdeklerin $r = 0, 1, 2$ için tekil değerleri, iki eksende de logaritmik ölçekle. Her kesikli doğru $n^{-r-1/2}$'nin bir katıdır ve $s_1$'de başlar. Noktalar, teoremin söylediği gibi, doğrularından hızlı düşer.
:::

Teoremdeki $r + \frac12$ üssü daha büyük olabilir mi? Hayır. $r \ge 0$ için şunları alın:
$$ c(t) = \sum_{j \ge 1} \frac{e^{2\pi i j t}}{j^{r + 1/2} \log(j + 1)} , \qquad k(x, y) = c(x - y) \quad \text{şurada: } [0, 1]^2 . $$
$\sum_j j^{2r} \cdot \frac{1}{j^{2r + 1} \log^2(j + 1)}$ toplamı sonludur, dolayısıyla serinin $L^2$ içinde $r$ kez türevi alınabilir ve $k$ hipotezi sağlar. $a_j(x) = e^{2 \pi i j x}$ ve $b_j(y) = e^{2 \pi i j y}$ ile @prop:hske-kernel-expansion önermesinin 2. maddesi gereğince tekil değerler $s_n = \frac{1}{n^{r + 1/2} \log(n + 1)}$'dir. Demek ki her $\varepsilon > 0$ için $n^{r + 1/2 + \varepsilon} s_n \to \infty$'dur.

## Köşegendeki bir sıçrama için kesin hız

@ex:hske-powers örneğinde $n^{-r-1/2}$ ile $n^{-r-1}$ arasındaki yarım kuvvet, tekilliğin basit biçiminden gelir: $r$. mertebeden türev köşegenin iki yanında da pürüzsüzdür ve köşegende sıçrar. Böyle çekirdekler için ilk terim bilinir. Bunu ispatsız ifade ediyoruz.

$a$ ve $b$, $[0, 1]$ üzerinde sürekli fonksiyonlar olsun ve
$$ k(x, y) = a(x) \, \frac{(x - y)_+^r}{r!} \, b(y) + k_1(x, y) , \qquad (x - y)_+^r = \begin{cases} (x - y)^r & \text{eğer } y < x , \\ 0 & \text{eğer } y > x , \end{cases} $$
olsun; burada $k_1$'in $x$'e göre $r + 1$. mertebeden türevi $L^2$'dedir. $a$ ve $k_1$ pürüzsüz ise $a(x) b(x)$, $\frac{\partial^r k}{\partial x^r}$'nin köşegenin $(x, x)$ noktasındaki sıçramasıdır. Bu pürüzsüzlük koşulu olmadan da şu geçerlidir:
$$ \lim_{n \to \infty} n^{r+1} s_n(K) = \Big( \frac1\pi \int_0^1 |a(x) b(x)|^{\frac{1}{r+1}} \, dx \Big)^{r+1} . $$ {#eq:hske-jump}

Bu, Birman ve Solomyak'ın homojen tekillikli çekirdekler üzerine bir teoreminin özel durumudur [@birmansolomyak1970; @birmansolomyak1977]. Biz [@fournaissobolev2026, Teorem 7.7] içindeki biçimi alıyoruz; orada $a$ ve $b$ aralığın uçlarında 0'dır. Öteki veriler bizim araçlarımızla çıkar. Bu yalnızca bir taslaktır. @thm:hske-smooth gereğince $n^{r+1} s_n(K_1) \to 0$'dır. $x = \varepsilon x'$, $y = \varepsilon y'$ değişken değiştirmesi $V^{r+1}$'in tekil değerlerini $\varepsilon^{r+1}$ ile çarptığından, bir uçtaki $\varepsilon$ genişliğinde bir şeridin sayıları, $r + 1$ ranklı bir operatör dışında, $s_n = O(\varepsilon^{r+1} n^{-r-1})$'dir. Bu küçük parçaları @lem:hske-approximation-numbers lemmasının 2. maddesi toplar.

$a = b = 1$ için limit, tablodaki gibi, $\pi^{-r-1}$'dir. $V$ için bu, kesin formülle uyuşur. $[-1, 1]^2$ üzerindeki $|x - y|$ çekirdeği $2 (x - y)_+ - (x - y)$'dir. Demek ki $r = 1$ ve $a = 2$'dir ve aralığın uzunluğu 2 olduğundan $n^2 s_n$'nin limiti $\big( \frac{1}{\pi} \cdot 2 \sqrt2 \big)^2 = \frac{8}{\pi^2} = 0.811$'dir. Bunu kontrol edebiliriz. $K u = \mu u$ ise iki türev $\mu u'' = 2 u$ verir. Tek fonksiyon olan özfonksiyonlar $n = 2, 4, 6, \dots$ için $\sin \frac{(n - 1) \pi x}{2}$'dir ve $s_n = \frac{8}{(n - 1)^2 \pi^2}$'dir. Demek ki $n^2 s_n$, $n = 10$ için $1.001$, $n = 20$ için $0.898$, $n = 40$ için $0.853$'tür ve $\frac{8}{\pi^2}$'ye yakınsar.

::: check chk:hske-smooth
1. $\min(x, y)$ çekirdeği için @thm:hske-smooth teoreminde hangi $r$'yi kullanabiliriz ve teorem ne verir? Kesin özdeğerlerle karşılaştırın.
2. $b \in L^2[0, 1]$ olmak üzere $[0, 1]^2$ üzerinde $k(x, y) = b(y) \cos(xy)$ olsun. Teorem $s_n$ hakkında ne söyler?
3. İspattaki $P$ operatörü $s_n$ sayılarını neden yalnızca indisin bir kaymasıyla değiştirir?
:::

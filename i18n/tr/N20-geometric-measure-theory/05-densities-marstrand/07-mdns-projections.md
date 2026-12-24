---
title: İzdüşümler
source: content/N20-geometric-measure-theory/05-densities-marstrand/07-mdns-projections.md
source_hash: "0e098f07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\theta \in [0, \pi)$ için $p_\theta(x) = x \cdot (\cos \theta, \sin \theta)$, $\theta$ yönündeki doğru üzerine izdüşüm olsun. Lipschitz sabiti $1$'dir, bu yüzden her $A \subset \mathbb{R}^2$ kümesi için şu geçerlidir:
$$ \dim_H p_\theta(A) \le \min(\dim_H A, 1) . $$ {#eq:mdns-projection-above}
Bir doğru parçasının bir yönde boyutu $0$ olan bir gölgesi vardır. Marstrand, kompakt bir kümenin yalnızca sıfır ölçülü bir yönler kümesinde boyut kaybettiğini ispatladı. Kaufman'ın ispatını [@kaufman1968] izliyoruz.

## Hemen hemen her yön

::: theorem thm:mdns-projections (Marstrand izdüşüm teoremi)
$A \subset \mathbb{R}^2$ kompakt olsun.

1. Lebesgue ölçüsüne göre hemen hemen her $\theta \in [0, \pi)$ için $\dim_H p_\theta(A) = \min(\dim_H A, 1)$ olur.
2. $\dim_H A > 1$ ise hemen hemen her $\theta \in [0, \pi)$ için $p_\theta(A)$ kümesinin uzunluğu pozitiftir.
:::

Bu teoreme **Marstrand izdüşüm teoremi** (Marstrand's projection theorem) denir [@marstrand1954]. $\theta \mapsto \dim_H p_\theta(A)$ fonksiyonunun ölçülebilir olduğunu bilmemiz gerekmez, çünkü sıfır ölçülü küme bir ölçünün enerjisinden gelir.

::: proof
$A$ üzerindeki sonlu bir $\mu$ ölçüsü için $\mu_\theta(B) = \mu(p_\theta^{-1}(B))$, bu ölçünün doğru üzerindeki görüntüsü olsun. Bu ölçü kompakt $p_\theta(A)$ kümesi üzerinde yaşar ve toplam kütlesi aynıdır. $z = |z| (\cos \alpha, \sin \alpha)$ için $p_\theta(z) = |z| \cos(\theta - \alpha)$ olur.

*Madde 1.* @eq:mdns-projection-above eşitsizliği gereğince geriye yalnızca alt sınır kalır. $0 < t < \min(\dim_H A, 1)$ olsun. @cor:mdns-energy-dimension gereğince $A$ üzerinde $I_t(\mu) < \infty$ olan sonlu bir $\mu \ne 0$ ölçüsü vardır. Tonelli teoremi (@thm:fub-tonelli) şunu verir:
$$ \int_0^\pi I_t(\mu_\theta) \, d\theta = \int \int \int_0^\pi \frac{d\theta}{|p_\theta(x - y)|^t} \, d\mu(x) \, d\mu(y) = c_t \, I_t(\mu) , \qquad c_t = \int_0^\pi \frac{d\theta}{|\cos \theta|^t} . $$
Burada $[0, \pi]$ üzerinde $|\cos \theta| \ge \frac{2}{\pi} |\theta - \frac{\pi}{2}|$ olduğundan $c_t \le \frac{\pi}{1 - t} < \infty$ olur. $t < 1$ koşuluna ihtiyaç duyduğumuz yer burasıdır. Böylece hemen hemen her $\theta$ için $I_t(\mu_\theta) < \infty$ olur ve o zaman @cor:mdns-energy-dimension gereğince $\dim_H p_\theta(A) \ge t$ olur. $\min(\dim_H A, 1)$ değerine artarak yaklaşan bir $t$ sayıları dizisi ve sıfır ölçülü kümelerin birleşimini alın.

*Madde 2.* Şimdi $A$ üzerinde $I_1(\mu) < \infty$ olan sonlu bir $\mu \ne 0$ ölçüsü vardır. $z \ne 0$ ve $r > 0$ için, $|p_\theta(z)| \le r$ olan $\theta \in [0, \pi)$ değerlerinin kümesinin ölçüsü, kosinüs için aynı sınır gereğince en çok $\pi r/|z|$ olur. $r_j = \frac1j$ için Fatou lemması ve Tonelli teoremi şunu verir:
$$ \int_0^\pi \int \liminf_{j \to \infty} \frac{\mu_\theta(\overline{B}(u, r_j))}{2 r_j} \, d\mu_\theta(u) \, d\theta \le \liminf_{j \to \infty} \frac{1}{2 r_j} \int \int \frac{\pi r_j}{|x - y|} \, d\mu(x) \, d\mu(y) = \frac{\pi}{2} I_1(\mu) , $$
çünkü $\mu_\theta(\overline{B}(p_\theta(x), r))$, $|p_\theta(x - y)| \le r$ olan $y$ noktalarının kümesinin $\mu$ ölçüsüdür. Böylece hemen hemen her $\theta$ için $\mu_\theta$ ölçüsünün Lebesgue ölçüsüne göre alt türevi, $\mu_\theta$'ya göre hemen hemen her $u$ noktasında sonludur. Böyle bir $\theta$'yı sabit tutalım ve $N$, doğrunun sıfır ölçülü bir kümesi olsun. $k \ge 1$ için $N_k$, alt türevin en çok $k$ olduğu $u \in N$ noktalarının kümesi olsun. @lem:hcov-derivative-bounds gereğince $\mu_\theta(N_k) \le k \, |N_k| = 0$ olur. Dolayısıyla $\mu_\theta(N) = 0$ olur. Demek ki sıfır ölçülü her kümenin $\mu_\theta$ ölçüsü $0$'dır. Ama $\mu_\theta(p_\theta(A)) = \mu(A) > 0$ olur ve $p_\theta(A)$ sıfır ölçülü bir küme değildir.
:::

::: example ex:mdns-product (Cantor kümelerinin çarpımları)
*Boyut $1$.* @def:rcfb-four-corner ile tanımlanan dört köşeli küme $F = C_4 \times C_4$ kümesidir. Burada $C_4$, basamakları $0$ ve $3$ olan, $4$ tabanındaki Cantor kümesidir. $C_4$ kümesini oranı $\frac14$ olan iki benzerlik kurar, bu yüzden $\dim_H C_4 = \log 2/\log 4 = \frac12$ ve $\dim_H F = 1$ olur. @thm:mdns-projections gereğince $F$'nin hemen hemen her izdüşümünün boyutu $1$'dir. @thm:rcfb-four-corner gereğince hemen hemen her izdüşümün uzunluğu $0$'dır, bu yüzden madde 2 boyutu $1$ olan kümeler için geçerli değildir. $\theta = 0$ yönünde $p_0(F) = C_4$ elde ederiz ve bunun boyutu $\frac12$'dir.

*$1$'den büyük boyut.* Ortadaki üçte birleri çıkarılmış iki Cantor kümesinin $C \times C$ çarpımı, oranı $\frac13$ olan dört benzerliğin çekicisidir. Boyutu $\log 4/\log 3 = 1.2619$ olur. Bu yüzden hemen hemen her izdüşümün uzunluğu pozitiftir. Ama $p_0(C \times C) = C$ kümesinin boyutu $0.6309$'dur. $\theta = \frac{\pi}{4}$ için izdüşüm $\frac{1}{\sqrt2} (C + C)$ kümesidir. $x, y \in C$ olmak üzere $\frac{x + y}{2}$ sayısının $3$ tabanındaki basamakları $0$, $1$, $2$ değerlerinin hepsini alabildiği için $C + C = [0, 2]$ elde ederiz ve izdüşüm, uzunluğu $\sqrt2$ olan bir aralıktır. @fig:mdns-projection her iki yönü gösterir.
:::

::: figure fig:mdns-projection {fig=n20-mdns-projection width=0.65}
$C \times C$ kümesinin üçüncü aşaması ve izdüşümleri. $\theta = 0$ için gölge, Cantor kümesinin bir aşamasıdır; $\theta = \frac{\pi}{4}$ için ise bir aralıktır.
:::

## Kaç istisnai yön vardır?

Sıfır ölçülü bir yönler kümesinin boyutu yine de büyük olabilir. $d\theta$ yerine istisnai küme üzerindeki bir ölçüyü koyarsak Kaufman'ın yöntemi bir sınır verir.

::: proposition prop:mdns-kaufman (Kaufman sınırı)
$A \subset \mathbb{R}^2$ kompakt ve $0 < u \le \min(\dim_H A, 1)$ olsun. O zaman şu geçerlidir:
$$ \dim_H \{ \theta \in [0, \pi) : \dim_H p_\theta(A) < u \} \le u . $$ {#eq:mdns-kaufman}
:::

Yönler kümesinin kompakt olması gerekmez, bu yüzden @lem:mdns-greedy sonucunu bu kümeyi içeren bir açık küme üzerinde kullanırız.

::: proof
$0 < t < u$ için $S_t = \{ \theta \in [0, \pi) : \mathcal{H}^t(p_\theta(A)) = 0 \}$ olsun. $\dim_H p_\theta(A) < u$ ise $\dim_H p_\theta(A) < t < u$ olan rasyonel bir $t$ için $\theta \in S_t$ olur. Sayılabilir bir birleşimin boyutu, boyutların supremumudur (@prop:haus-countable-stability). Bu yüzden $\dim_H S_t \le t$ olduğunu göstermek yeter.

$\dim_H S_t > t$ olduğunu varsayalım. O zaman $t < \tau \le 1$ ve $\mathcal{H}^\tau(S_t) > 0$ olan bir $\tau$ vardır. Bu adımın her küme için geçerli olduğu @thm:mdns-frostman ispatındaki gibi, $h = \mathcal{H}^\tau_\infty(S_t) > 0$ olur. $t < \dim_H A$ olduğundan $A$ üzerinde kütlesi $M > 0$ olan ve $I_t(\mu) < \infty$ koşulunu sağlayan bir $\mu$ ölçüsü vardır. $\varepsilon > 0$ olsun.

*Bir açık küme.* $G$, $\mathcal{H}^t_\infty(p_\theta(A)) < \varepsilon$ olan $\theta \in (0, \pi)$ değerlerinin kümesi olsun. Bu küme, belki $0$ noktası dışında, $S_t$ kümesini içerir, bu yüzden $\mathcal{H}^\tau_\infty(G) \ge h$ olur. Ayrıca $G$ açıktır. Çünkü $\theta \in G$ ise bir örtünün kümelerini biraz büyütebiliriz; öyle ki bu kümeler açık olur ve toplamları hâlâ $\varepsilon$'dan küçük kalır. Bunlar kompakt $p_\theta(A)$ kümesini ve $\theta$'ya yakın $\theta'$ için $p_{\theta'}(A)$ kümesini de örter, çünkü $|p_\theta(x) - p_{\theta'}(x)| \le |x| \, |\theta - \theta'|$ olur.

*$G$ üzerinde bir ölçü.* $G$ kümesi, $[0, 4)$ içindeki dyadik aralıklardan kendisinin içerdiklerinin birleşimidir, dolayısıyla bunların maksimal olanlarının ayrık birleşimidir. $\lambda$, bu aralıklar için $n = 1$ ve $\tau$ üssüyle @lem:mdns-greedy sonucunun verdiği ölçü olsun. Bu ölçü $G$ üzerinde yaşar ve $\kappa = 2^\tau/\omega_\tau$ olmak üzere şunu sağlar:
$$ \kappa h \le \lambda(G) \le 4^\tau \le 4 . $$ {#eq:mdns-lambda-mass}
Uzunluğu $r$ olan bir aralık, kenarı $\ell \in (r, 2r]$ olan dyadik aralıkların en çok ikisiyle kesişir. Bu yüzden, @thm:mdns-frostman ispatındaki gibi, bu aralığın $\lambda$ ölçüsü en çok $2 (2r)^\tau \le 4 r^\tau$ olur.

*$\lambda$ ile bir ortalama.* $z \ne 0$ olsun. $0 < \varrho < |z|$ için, $|p_\theta(z)| \le \varrho$ olan $\theta \in [0, \pi)$ değerlerinin kümesi, uzunluğu en çok $\pi \varrho/|z|$ olan en çok iki aralıktan oluşur. Bu yüzden ölçüsü en çok $8 (\pi \varrho/|z|)^\tau$ olur. Katmanlı pasta formülü $\varrho = v^{-1/t}$ ile şunu verir:
$$ \int \frac{d\lambda(\theta)}{|p_\theta(z)|^t} \le \int_0^{|z|^{-t}} 4 \, dv + \int_{|z|^{-t}}^\infty \frac{8 \pi^\tau}{|z|^\tau} v^{-\tau/t} \, dv = \Big( 4 + \frac{8 \pi^\tau t}{\tau - t} \Big) \frac{1}{|z|^t} . $$
$c$, parantez içindeki sabit olsun. Tonelli teoremi gereğince $\int I_t(\mu_\theta) \, d\lambda(\theta) \le c \, I_t(\mu)$ olur. Bu yüzden $I_t(\mu_\theta) \le c \, I_t(\mu)/\lambda(G)$ olan bir $\theta \in G$ vardır. @eq:mdns-energy-content ve @eq:mdns-lambda-mass gereğince şu elde edilir:
$$ \varepsilon > \mathcal{H}^t_\infty(p_\theta(A)) \ge \frac{\omega_t}{2^t} \cdot \frac{M^2 \, \kappa h}{4 c \, I_t(\mu)} . $$
Sağ taraf pozitiftir ve $\varepsilon$'a bağlı değildir. Küçük $\varepsilon$ için bu bir çelişkidir.
:::

$u = 1$ için sınır hiçbir şey söylemez, çünkü her yönler kümesinin boyutu en çok $1$'dir. $u < 1$ için ise yeni bir bilgidir. En iyi sınır, sonraki kısımda anlatıldığı gibi, elli yıldan daha uzun bir süre sonra bulundu.

::: check chk:mdns-projections
1. @thm:mdns-projections içindeki madde 1'in ispatı $t < 1$ koşulunu nerede kullanır?
2. $A$ bir doğru parçası olsun. $u = 1$ için hangi yönler istisnaidir ve @prop:mdns-kaufman, $u < 1$ için ne söyler?
3. Teoremin 2. maddesi $p_\theta(A)$ kümesinin bir aralık içerdiğini söyler mi?
:::

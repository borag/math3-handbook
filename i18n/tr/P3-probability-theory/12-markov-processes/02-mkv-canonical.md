---
title: Kanonik zincir
source: content/P3-probability-theory/12-markov-processes/02-mkv-canonical.md
source_hash: "4630d68b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

AR(1) zinciri, bağımsız normal değişkenlerden oluşan bir diziden kurulmuştu. Yalnızca bir $P$ çekirdeği ve bir $\mu$ başlangıç dağılımı verildiğinde bir zincir var mıdır? Zincirin yollar üzerindeki dağılımı zorunlu olarak belirlidir. $(X_n)$, $P$ çekirdeğine ve $\mu$ başlangıç dağılımına sahip bir zincirse, @prop:mkv-kernel-compose önermesinin 3. maddesi ve kule kuralı gereğince,
$$ \mathbb{P}(X_0 \in B_0, \ldots, X_n \in B_n) = \int_{B_0} \mu(dx_0) \int_{B_1} P(x_0, dx_1) \cdots \int_{B_n} P(x_{n-1}, dx_n) . $$ {#eq:mkv-fdd}
$n = 1$ için sağ taraf $\mathbb{E}[\mathbf{1}_{B_0}(X_0) P(X_0, B_1)]$ olur ve sonraki her adım aynı şekilde bir integral daha ekler.

::: definition def:mkv-canonical (Kanonik zincir)
$\Omega = E^{\mathbb{N}}$ çarpım σ-cebiriyle birlikte alınsın, $X_n(\omega) = \omega_n$ koordinatlar olsun ve $\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$ olsun. $P$ çekirdeğine ve $\mu$ başlangıç dağılımına sahip **kanonik zincir** (canonical chain), $\Omega$ üzerinde, her $n$ ve her $B_0, \ldots, B_n \in \mathcal{E}$ için @eq:mkv-fdd eşitliğini sağlayan bir $\mathbb{P}_\mu$ olasılığı altındaki $(X_n)$ dizisidir. $\mathbb{P}_{\delta_x}$ için $\mathbb{P}_x$ yazarız; beklenen değerler için $\mathbb{E}_\mu$ ve $\mathbb{E}_x$ yazarız.
:::

$\{X_0 \in B_0, \ldots, X_n \in B_n\}$ kümeleri, çarpım σ-cebirini üreten bir π-sistemi oluşturur. Bu yüzden böyle bir $\mathbb{P}_\mu$ en çok bir tanedir (@thm:pspace-law-unique). $P$ çekirdeğine ve $\mu$ başlangıç dağılımına sahip her zincirin $E^{\mathbb{N}}$ üzerindeki dağılımı $\mathbb{P}_\mu$'dür. Varlık ise bir sonraki teoremdir.

::: theorem thm:mkv-ionescu-tulcea (Ionescu-Tulcea teoremi)
$(E, \mathcal{E})$ bir ölçülebilir uzay, $\mu$, $E$ üzerinde bir dağılım ve $P$, $E$ üzerinde bir Markov çekirdeği olsun. O zaman $E^{\mathbb{N}}$ üzerinde @eq:mkv-fdd eşitliğini sağlayan tek bir $\mathbb{P}_\mu$ olasılığı vardır. $n$. adımın çekirdeği bütün geçmişe bağlı olduğunda, yani $E^{n+1}$'den $E$'ye bir $P_n$ olasılık çekirdeği olduğunda da aynısı geçerlidir.
:::

Bu, **Ionescu-Tulcea teoremi**dir (Ionescu-Tulcea theorem). Teoremi yalnızca sayılabilir bir $S$ kümesi için ispatlıyoruz. Durumları numaralandırın, böylece $S \subseteq \mathbb{N} \subseteq \mathbb{R}$ olur. $\nu_{n+1}$, $S^{n+1}$ içindeki $(x_0, \ldots, x_n)$ noktasına $\mu(x_0) P(x_0, x_1) \cdots P(x_{n-1}, x_n)$ kütlesini veren, $\mathbb{R}^{n+1}$ üzerindeki dağılım olsun. $P$'nin her satırının toplamı $1$ olduğundan $\nu_{n+2}(B \times \mathbb{R}) = \nu_{n+1}(B)$ olur. Kolmogorov genişleme teoremi (@thm:indep-kolmogorov-extension), $\mathbb{R}^{\mathbb{N}}$ üzerinde bu dağılımlara sahip bir olasılık verir ve bu olasılık $S^{\mathbb{N}}$ üzerinde yaşar. Genel bir $E$ için topoloji yoktur, bu yüzden Kolmogorov'un ispatındaki kompakt kümeler kullanılamaz. Ionescu Tulcea'nın ispatı onların yerine çekirdekleri kullanır ve $E$ üzerinde hiçbir koşul gerektirmez [@ionescutulcea1949].

$\theta \colon \Omega \to \Omega$ kayması $\theta(\omega_0, \omega_1, \ldots) = (\omega_1, \omega_2, \ldots)$ ile tanımlanır ve $\theta_n$, $\theta$'nın $n$ kez uygulanmasıdır. Böylece $X_k \circ \theta_n = X_{n+k}$ olur ve $F \circ \theta_n$, $F$ değişkeninin yolun $n$ anından sonraki kısmı üzerinde hesaplanmış hâlidir. $\Omega$ üzerinde sınırlı ve ölçülebilir bir $F$ için $x \mapsto \mathbb{E}_x[F]$ dönüşümü ölçülebilirdir. Bu, $F = \mathbf{1}_{\{X_0 \in B_0, \ldots, X_k \in B_k\}}$ için @eq:mkv-fdd eşitliğinden ve @prop:mkv-kernel-compose önermesinin 1. maddesinden çıkar. π-λ teoremi (N6, @thm:salg-pi-lambda) bunu ölçülebilir kümelerin bütün gösterge fonksiyonlarına genişletir. Basit fonksiyonlar ve monoton yakınsaklık da bunu bütün $F$'lere genişletir.

Markov özelliği artık koşullu dağılımlar hakkında bir ifade olarak okunur: $\mathcal{F}_n$ verildiğinde gelecekteki yol $X \circ \theta_n$, $\mathbb{P}_{X_n}$ dağılımına sahiptir. Sembollerle, sınırlı ve ölçülebilir her $F$ için,
$$ \mathbb{E}_\mu[F \circ \theta_n \mid \mathcal{F}_n] = \mathbb{E}_{X_n}[F] \quad \text{hemen hemen kesin olarak} . $$ {#eq:mkv-simple-markov}
$F = \mathbf{1}_{\{X_0 \in B_0, \ldots, X_k \in B_k\}}$ ve $A = \{X_0 \in A_0, \ldots, X_n \in A_n\}$ için hem $\mathbb{E}_\mu[F \circ \theta_n ; A]$ hem de $\mathbb{E}_\mu[\mathbb{E}_{X_n}[F] ; A]$, $n + k + 1$ integralli @eq:mkv-fdd ile verilir. π-λ teoremi eşitliği bütün $A \in \mathcal{F}_n$ kümelerine ve bütün $F$ gösterge fonksiyonlarına genişletir. Basit fonksiyonlar ve monoton yakınsaklık da onu sınırlı ve ölçülebilir her $F$'ye genişletir.

::: check chk:mkv-canonical
1. @eq:mkv-fdd eşitliğini sonlu bir küme üzerinde $n = 2$ için bir toplam olarak yazın.
2. Kanonik zincir için, bir $n \ge 5$ değerinde $X_n \in B$ olması olayını, bir $C$ yol kümesi için $\theta_5^{-1}(C)$ olarak yazın.
3. Sayılabilir durumda, genişleme teoreminin verdiği dağılım neden $S^{\mathbb{N}}$'ye $1$ olasılığını verir?
:::

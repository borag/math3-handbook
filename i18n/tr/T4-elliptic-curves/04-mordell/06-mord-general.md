---
title: Genel durum ve Weil
source: content/T4-elliptic-curves/04-mordell/06-mord-general.md
source_hash: "cc5160b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f(x) = x^3 + ax^2 + bx + c$ polinomunun rasyonel kökü yoksa $E(\mathbb{Q})$ grubunda mertebesi 2 olan nokta yoktur ve @sec:mord-weak kısmındaki dönüşümler $\mathbb{Q}$ üzerinde tanımlı değildir. Standart çıkış yolu, kökler görünene kadar cismi genişletmektir.

## Köklerin cismine geçmek

$E$, @eq:mord-integral eğrisi olsun, $e_1, e_2, e_3$, $f$ polinomunun $\mathbb{C}$ içindeki kökleri olsun ve $K = \mathbb{Q}(e_1, e_2, e_3)$ olsun. Bu, $f$ polinomunun parçalanma cismidir. $\mathbb{Q}$ üzerinde derecesi en çok 6 olan ve grubu $G$ olan bir Galois genişlemesidir. $K$ üzerinde mertebesi 2'yi bölen noktalar $O$ ve üç tane $(e_i, 0)$ noktasıdır, dolayısıyla $E(K)$ hepsini içerir. Bu dört noktalı gruba $E[2]$ deyin.

$G$ grubu $E(K)$ üzerinde koordinatlar aracılığıyla etki eder ve $\sigma(O) = O$ olur. @prop:glaw-formulas içindeki toplama formüllerinin katsayıları rasyoneldir, dolayısıyla $\sigma(P + Q) = \sigma(P) + \sigma(Q)$ olur. $G$'nin tamamı tarafından sabit bırakılan bir noktanın koordinatları $G$'nin sabit cismindedir ve bu cisim $\mathbb{Q}$'dur.

::: lemma lem:mord-kernel (K'ya geçişin çekirdeği)
$E(\mathbb{Q}) \to E(K)$ içerme dönüşümü bir $E(\mathbb{Q})/2E(\mathbb{Q}) \to E(K)/2E(K)$ homomorfizması doğurur. Bu homomorfizmanın çekirdeğinin eleman sayısı en çok $4^{[K : \mathbb{Q}]} \leq 4^6$'dır.
:::

::: proof
Çekirdek, bir $Q_P \in E(K)$ için $P = 2Q_P$ olan $P \in E(\mathbb{Q})$ noktalarının sınıflarından oluşur. Çekirdeğin her sınıfından böyle bir $P$ ve her biri için bir $Q_P$ seçin. $\sigma \in G$ için şu eşitlik geçerlidir:
$$ 2\sigma(Q_P) = \sigma(2Q_P) = \sigma(P) = P = 2Q_P , $$
dolayısıyla $\sigma(Q_P) - Q_P$ noktası $E[2]$ içindedir. Bu, $c_P : G \to E[2]$, $\sigma \mapsto \sigma(Q_P) - Q_P$ fonksiyonunu verir.

Seçilen iki nokta için $c_P = c_{P'}$ olsun. O zaman $R = Q_P - Q_{P'}$ her $\sigma \in G$ için $\sigma(R) = R$ eşitliğini sağlar, yani $R \in E(\mathbb{Q})$ olur. Buradan $P - P' = 2R$ noktası $2E(\mathbb{Q})$ içindedir ve iki sınıf aynıdır. Demek ki çekirdeğin sınıfları, $4^{|G|}$ elemanı olan $G \to E[2]$ fonksiyonları kümesine birebir gider.
:::

$c_P$ fonksiyonu, A5'teki Kummer teorisinde (@thm:kumm-pure) $\sigma(\alpha)/\alpha$ birim kökünün rolünü oynar: bir rasyonel noktanın yarısı, $\sigma$ altında mertebesi 2'yi bölen bir nokta kadar değişir.

Argümanın öbür yarısı $E(K)/2E(K)$ grubunun sonlu olmasıdır. $K$ üzerinde eğri $y^2 = (x - e_1)(x - e_2)(x - e_3)$ olur ve
$$ P \mapsto (x - e_1, x - e_2) \in (K^\times/K^{\times 2})^2 $$
dönüşümü $\alpha$'yı genelleştirir. Mertebesi 2 olan noktalarda uygun biçimde tanımlandığında $E(K)/2E(K)$ üzerinde birebirdir. Görüntüsü, $K$'nın $2\Delta$'yı bölmeyen her asalında değerlemesi çift olan sınıflar arasındadır. Bu alt grup sonludur, çünkü $K$'nın sınıf grubu sonludur ve tersinir elemanlar grubu sonlu üreteçlidir. Bu cilt, cebirsel sayı teorisinin bu iki olgusunu ispatlamaz. T2 her ikisini de ispatlar (@thm:fcls-finite, @thm:unth-dirichlet). Argümanın tamamı için [@silverman2009, Kısım VIII.1 ve Önerme X.1.4] kaynağına, $\mathbb{Q}$ üzerindeki dönüşüm için Bölüm 5'e bakın.

Bunu kabul edersek $E(\mathbb{Q})/2E(\mathbb{Q})$ grubu, çekirdeği sonlu olan sonlu bir gruba gider, dolayısıyla sonludur. Bu, Mordell teoreminin ispatını tamamlar: iniş teoremi, @sec:mord-weak kısmındaki gibi, @eq:mord-integral modelinin naif yüksekliğiyle uygulanır. İspat bu ciltte, mertebesi 2 olan rasyonel noktası bulunan eğriler için tamdır. Diğer eğrilerde ispat, $K$ üzerindeki anılan sonluluğa dayanır.

## Weil teoremi

André Weil, 1929 tarihli tezinde Mordell teoremini genişletti. $\mathbb{Q}$ yerine herhangi bir sayı cismini, eliptik eğri yerine de herhangi bir cinsteki bir eğrinin Jacobi varyetesini aldı.

::: theorem thm:mord-weil (Eliptik eğriler için Mordell-Weil teoremi)
$K$ bir sayı cismi ve $E$, $K$ üzerinde bir eliptik eğri olsun.

(a) Her $m \geq 2$ tam sayısı için $E(K)/mE(K)$ grubu sonludur.

(b) $E(K)$ grubu sonlu üreteçlidir.
:::

\(a) maddesi zayıf Mordell-Weil teoremidir, (b) maddesi ise **Mordell-Weil teoremi** (Mordell-Weil theorem) olarak bilinir. İkisi de [@silverman2009, Kısım VIII.1 ve VIII.6] içinde ispatlanır. (b)'nin ispatı, iniş teoremini $K$'nın bütün mutlak değerlerini kullanan bir yükseklikle işletir. (a)'nın ispatı, $K(E[m])$ sayı cisimlerinin sınıf grubuna ve tersinir elemanlarına ihtiyaç duyar.

$E(K)$ grubuna, $E$'nin $K$ üzerindeki **Mordell-Weil grubu** (Mordell-Weil group) denir. @thm:fab-structure gereğince bu grup $\mathbb{Z}^r \times E(K)_{\mathrm{tors}}$ biçimindedir ve $r$, $E$'nin $K$ üzerindeki rankıdır. Grup cisme bağlıdır. @ex:mord-x3-minus-2x örneğindeki $y^2 = x^3 - 2x$ eğrisinin $\mathbb{Q}$ üzerinde rankı 1'dir. $\mathbb{Q}(i)$ üzerinde yeni noktaları vardır. Örneğin $(-2, 2i)$ noktası, $(2, 2)$ noktasının $(x, y) \mapsto (-x, iy)$ altındaki görüntüsüdür.

::: check chk:mord-general
1. $f(x) = x^3 - 2$ için parçalanma cisminin derecesi $[K : \mathbb{Q}]$ kaçtır?
2. @lem:mord-kernel ispatında $\sigma(Q_P)$ neden $E(K)$ içindedir?
3. $(x, y) \mapsto (-x, iy)$ dönüşümü $y^2 = x^3 - 2x$ eğrisini neden kendisine götürür?
:::

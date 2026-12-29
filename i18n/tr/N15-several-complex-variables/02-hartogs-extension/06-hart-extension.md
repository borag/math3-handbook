---
title: "Kompakt delikler üzerine Hartogs teoremi"
source: content/N15-several-complex-variables/02-hartogs-extension/06-hart-extension.md
source_hash: "5aee7277"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 2.2'de delik bir noktaydı ya da bir yuvarın içindeki bir yuvardı. Şimdi delik, bir $\Omega$ açık kümesinin içindeki herhangi bir kompakt $K$ kümesidir. Çemberlerden oluşan bir aile gerekmez. Bunun yerine denklemi kullanırız.

::: theorem thm:hart-extension (Hartogs genişletme teoremi) {lean="none: not in Mathlib"}
$n \ge 2$ olsun, $\Omega \subseteq \mathbb{C}^n$ açık olsun ve $K \subset \Omega$, $\Omega \setminus K$ bağlantılı ve boş olmayan bir küme olacak biçimde, boş da olabilen kompakt bir küme olsun. O zaman her $f \in \mathcal{O}(\Omega \setminus K)$'nin tam olarak bir $F \in \mathcal{O}(\Omega)$ genişlemesi vardır.
:::

Bu teoreme **Hartogs genişletme teoremi** (Hartogs' extension theorem) denir. İspattan önce @fig:hart-cutoff içindeki fikre bakın. $f$'yi, $K$ yakınında 0 ve $K$'den uzakta 1 olan pürüzsüz bir fonksiyonla çarpın. Çarpım bütün $\Omega$ üzerinde tanımlı ve pürüzsüzdür ve $K$'den uzakta $f$'ye eşittir. Holomorf değildir, ama $\bar\partial$ hatası kompakt desteklidir. @thm:hart-compact hatayı kaldırır ve dış sınırın yakınında hiçbir şeyi değiştirmez.

::: figure fig:hart-cutoff {fig=n15-hart-cutoff width=0.7}
İspattaki kümeler. $K$ koyu renkli kümedir ve onun çevresindeki boyalı küme $\chi$'nin desteğidir. $f \bar\partial \chi$ formu, $0 < \chi < 1$'in olabildiği, iki eğri arasındaki halkanın dışında 0'dır. $\Omega$'nın desteğin dışındaki açık renkli kısmında $\chi = 0$ ve $u = 0$'dır, dolayısıyla $F = f$'dir.
:::

::: proof
$K$ boşsa $F = f$ alın. $K$ boş olmasın.

*Kesme fonksiyonu.* $\delta > 0$, $K$'ye uzaklığı en çok $2\delta$ olan noktalar $\Omega$ içinde olacak kadar küçük olsun (@cor:mcont-nearest-point). @prop:pou-cutoff gereğince, $K$'ye uzaklığı en çok $\delta$ olan bütün noktalarda $\chi = 1$ ve uzaklığı en az $2\delta$ olan bütün noktalarda $\chi = 0$ olan bir $\chi \in C^\infty_c(\Omega)$ vardır. $\Omega \setminus K$ üzerinde $F_0 = (1 - \chi) f$ ve $K$ üzerinde $F_0 = 0$ koyun. O zaman $K$ yakınında $F_0 = 0$'dır, dolayısıyla $F_0 \in C^\infty(\Omega)$'dır.

*Hata.* $\bar\partial f = 0$ olduğundan $\Omega \setminus K$ üzerinde $\bar\partial F_0 = - f \, \bar\partial\chi$'dir. $g$, $\Omega \setminus K$ üzerinde $f \, \bar\partial\chi$ formu, $K$ üzerinde ve $\Omega$'nın dışında $g = 0$ olsun. Desteği $\operatorname{supp} \chi$ içindedir ve $K$'ye yakın noktalarla karşılaşmaz. Demek ki $g$, $\mathbb{C}^n$ üzerinde kompakt destekli pürüzsüz bir formdur. $\bar\partial$-kapalıdır: $\Omega \setminus K$ üzerinde $\bar\partial (f \chi)$'dir, başka yerlerde her noktanın yakınında 0'dır.

*Düzeltme.* @thm:hart-compact gereğince $\bar\partial u = g$ olan bir $u \in C^\infty_c(\mathbb{C}^n)$ vardır. Şunu koyun:
$$ F = F_0 + u = (1 - \chi) f + u \qquad \text{şu küme üzerinde: } \Omega . $$ {#eq:hart-correction}
O zaman $\bar\partial F = -g + g = 0$'dır, dolayısıyla @prop:hsev-dbar gereğince $F \in \mathcal{O}(\Omega)$'dır.

*$f$'yi genişletir.* $S = \operatorname{supp} \chi$ olsun ve $V$, $\mathbb{C}^n \setminus S$'nin sınırsız bileşeni olsun. @thm:hart-compact ispatındaki gibi, böyle tam olarak bir bileşen vardır. $u$ fonksiyonu $V$ üzerinde holomorftur ve büyük $\lvert z \rvert$ için 0'dır, dolayısıyla $V$ üzerinde $u = 0$'dır. $S$ boş olmadığından $V \ne \mathbb{C}^n$'dir ve $V$'nin bir $p$ sınır noktası vardır. $\mathbb{C}^n \setminus S$ açık kümesinin bir bileşeninin bir sınır noktası $\mathbb{C}^n \setminus S$ içinde değildir. Demek ki $p \in S \subset \Omega$'dır ve $\Omega$, $p$'nin bir komşuluğudur. Dolayısıyla $V \cap \Omega$ boş değildir. Açıktır ve $K \subseteq S$ ile kesişmez. $V \cap \Omega$ üzerinde $\chi = 0$ ve $u = 0$'dır, dolayısıyla $F = f$'dir. $\Omega \setminus K$ bağlantılı olduğundan, @thm:hsev-identity gereğince $\Omega \setminus K$ üzerinde $F = f$'dir.

*Tam olarak bir genişleme vardır.* Önce, $\Omega$ bağlantılıdır. Bağlantılı $\Omega \setminus K$ kümesi $\Omega$'nın bir bileşeni içindedir. Başka bir bileşen $K$'nin bir alt kümesi olurdu. $\Omega$ içinde kapalı olurdu, dolayısıyla $\mathbb{C}^n$'nin kompakt ve açık bir alt kümesi olurdu; böyle bir küme boştur. İki genişleme $\Omega \setminus K$ açık kümesi üzerinde eşittir, dolayısıyla $\Omega$ üzerinde eşittir.
:::

Leon Ehrenpreis 1961'de bu türden bir ispat verdi. $u$ fonksiyonu $K$ yakınında 0 olmak zorunda değildir. Orada $F = u$'dur, dolayısıyla genişleme düzeltmenin kendisidir.

## Koşullar

*Boyut.* $n = 1$ için $\Delta \setminus \{0\}$ üzerindeki $\frac1z$ fonksiyonu genişlemez. İspatta $g = \frac1z \bar\partial \chi$'nin $m_0 = \int \bar\partial(\chi) \frac1z \, d\lambda = - \pi$ momenti vardır; bu, $\chi$ için 0 noktasındaki @eq:hart-pompeiu-compact gereğincedir. Demek ki Cauchy dönüşümü uzakta 0 değildir.

*Tümleyen bağlantılıdır.* $\Omega = B(0, 2) \subset \mathbb{C}^2$ ve $K$, $\lvert (z, w) - (1, 0) \rvert = \frac12$ küresi olsun. $\Omega \setminus K$ kümesinin kürenin içinde ve dışında iki parçası vardır ve içeride $z \ne 0$'dır. İçeride $f = \frac1z$, dışarıda $f = 0$ koyun. O zaman $f \in \mathcal{O}(\Omega \setminus K)$'dir. $\Omega$'ya bir genişleme bir açık küme üzerinde 0 olurdu, dolayısıyla @thm:hsev-identity gereğince her yerde 0 olurdu. Demek ki $f$'nin genişlemesi yoktur.

*Delik kompakttır.* $\Omega$'nın sınırına ulaşan bir delik kalabilir.

::: example ex:hart-line (Bir doğrusu eksik bir kabuk)
$\Omega = \{ (z, w) \in B(0, 2) : z \ne 0 \}$ ve $K = \{ (z, w) \in \Omega : \lvert (z, w) \rvert \le 1 \}$ olsun. $\Omega \setminus K$ kümesi, $z = 0$ doğrusu çıkarılmış bir kabuktur. $f = \frac1z$ fonksiyonu onun üzerinde holomorftur ve $\Omega$'ya genişler. Ama $K$ kompakt değildir: $(\frac1m, 0)$ noktalarını içerir ve bunların limiti $\Omega$ içinde değildir. Demek ki teorem burada hiçbir şey söylemez.

Şimdi aynı soruyu $\Omega$ yerine $B(0, 2)$ yuvarı için sorun. Doğrusu çıkarılmış kabuk, $K_1 = \overline{B}(0, 1) \cup \{ z = 0 \}$ ile, $B(0, 2) \setminus K_1$'dir. Bu küme $B(0, 2)$ içinde kapalıdır, ama o da kompakt değildir: $\lvert (z, w) \rvert = 2$ küresine ulaşır. $\frac1z$ fonksiyonunun yuvara genişlemesi yoktur.

Doğrusu çıkarılmış kabuk üzerindeki sınırlı bir fonksiyon ise yuvara genişler. Kısım 2.7 doğruyu kapatır, sonra @cor:hart-isolated deliği kapatır.
:::

Teorem sıfırlar hakkında yeni bilgi verir. $f$, $n \ge 2$ ile $\mathbb{C}^n$ üzerinde holomorf olsun. Sıfırları kompakt bir küme oluşturuyorsa $\frac1f$ bu kümenin çevresinde holomorftur ve onun içine genişler. Demek ki hiç sıfır yoktur: @exr:hart-zeros-compact.

::: check chk:hart-extension
1. $\Omega = \Delta^2$ ve $K = \{ (z, 0) : \lvert z \rvert \le \frac12 \}$ olsun. $\Omega \setminus K$ bağlantılı mıdır? $\frac1w$ teoremle çelişir mi?
2. İspat, $\Omega \setminus K$'nin bağlantılı olduğunu nerede kullanır?
3. $f$ zaten $\Omega$ üzerinde holomorf olsun. @eq:hart-correction içindeki $u$ nedir?
:::

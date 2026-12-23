---
title: "G üzerinde Fourier dönüşümü"
source: content/N8-fourier-analysis/09-finite-abelian-groups/03-fagr-fourier.md
source_hash: "cadeb43f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$'nin iki karakterinin $\chi\psi$ çarpımı bir karakterdir, $\overline{\chi}$ de öyledir ve $\chi \overline{\chi} = \chi_0$'dır. Demek ki karakterler, sıfırın yerinde $\chi_0$ olmak üzere, çarpma altında bir değişmeli grup oluşturur.

::: definition def:fagr-dual-group (Dual grup)
Bir $G$ **sonlu değişmeli grubun duali** (dual of a finite abelian group) ya da dual grubu, $G$'nin karakterlerinin, $(\chi\psi)(x) = \chi(x)\psi(x)$ çarpmasıyla alınan $\hat G$ kümesidir.
:::

::: lean def:fagr-dual-group
:::

@prop:fagr-cyclic-characters gereğince $k \mapsto \chi_k$, $\mathbb{Z}/N\mathbb{Z}$'den onun [[finite-dual-group|dual grubuna]] birebir örten bir homomorfizmadır. Birebir örten homomorfizmalara izomorfizma denir ve $G \cong H$, $G$'den $H$'ye bir izomorfizma bulunduğu anlamına gelir. Demek ki $\mathbb{Z}/N\mathbb{Z}$'nin duali $\mathbb{Z}/N\mathbb{Z}$'nin bir kopyasıdır. Genel bir $G$ grubu için önce karakterleri sayarız. İspat onları, her seferinde bir eleman ekleyerek kurar.

::: theorem thm:fagr-dual-size (Karakterlerin sayısı)
$H$, $G$'nin bir alt grubu olsun. $H$'nin her karakteri, $G$'nin tam olarak $|G| / |H|$ karakterinin kısıtlamasıdır. Özel olarak
$$ |\hat G| = |G| , $$ {#eq:fagr-dual-size}
ve $G$'deki her $x \ne 0$ için, $G$'nin $\chi(x) \ne 1$ olan bir $\chi$ karakteri vardır.
:::

::: proof
$H \ne G$ ise $H$'nin dışında bir $a \in G$ seçin ve $m$, $ma \in H$ olan en küçük pozitif tam sayı olsun. $K$, $h \in H$ ve $j \in \mathbb{Z}$ olmak üzere bütün $h + ja$'ların kümesi olsun. Bu bir alt gruptur. $K$'nin her elemanı, $h \in H$ ve $0 \le j < m$ olan tek bir çift için $h + ja$'dır. Böyle bir çift elde etmek için $ma$'nın katlarını çıkarın. Böyle başka bir çift yoktur: $0 \le j' \le j < m$ ile $h + ja = h' + j'a$ ise $(j - j')a \in H$ olur, dolayısıyla $m$'nin seçimi gereğince $j = j'$ ve $h = h'$ olur. Demek ki $|K| = m|H|$'dir.

$\psi$, $H$'nin bir karakteri olsun. $K$'nin bir $\chi$ karakteri $\psi$'nin genişlemesiyse $z = \chi(a)$ için $z^m = \chi(ma) = \psi(ma)$ ve $\chi(h + ja) = \psi(h) z^j$ olur, dolayısıyla $z$, $\chi$'yi belirler. Tersine, $z$, $z^m = \psi(ma)$ olan $m$ sayıdan biri olsun; bunların modülü $1$'dir. $h \in H$ ve $0 \le j < m$ için $\chi(h + ja) = \psi(h) z^j$ koyun. $h + ja$ ile $h' + j'a$'yı toplayın. $j + j' < m$ ise toplamdaki değer $\psi(h + h') z^{j + j'}$, yani iki değerin çarpımıdır. $j + j' \ge m$ ise toplam $(h + h' + ma) + (j + j' - m)a$'dır ve bunun $\psi(h + h') \psi(ma) z^{j + j' - m} = \psi(h) \psi(h') z^{j + j'}$ değeri yine çarpımdır. Demek ki $\chi$, $K$'nin bir karakteridir ve $\psi$'nin $K$'ye tam olarak $m = |K|/|H|$ genişlemesi vardır.

$K \ne G$ ise adımı $H$ yerine $K$ ile yineleyin. Alt gruplar büyür, dolayısıyla sonlu sayıda adımdan sonra $G$'ye ulaşırlar. Genişlemelerin sayıları çarpılır ve çarpımları $|G|/|H|$'dir. $H = \{0\}$ alt grubunun tek bir karakteri vardır ve bu, @eq:fagr-dual-size eşitliğini verir.

Şimdi $x \ne 0$'ın mertebesi $m \ge 2$ ve $H = \{0, x, \dots, (m - 1)x\}$ olsun. $\psi(jx) = e^{2\pi i j/m}$ fonksiyonu, $H$'nin $\psi(x) \ne 1$ olan bir karakteridir ve $G$'ye genişler.
:::

::: lean thm:fagr-dual-size
:::

$G \to \mathbb{C}$ fonksiyonları, boyutu $|G|$ olan bir vektör uzayı oluşturur. @thm:fagr-orthogonality gereğince karakterler bu uzayda ortonormaldir ve @eq:fagr-dual-size gereğince sayıları boyuta eşittir. Demek ki karakterler, $G$ üzerindeki fonksiyonların bir ortonormal tabanını oluşturur.

## Dönüşüm ve tersi

::: definition def:fagr-fourier ($G$ üzerinde Fourier dönüşümü)
Burada **sonlu değişmeli gruplar üzerinde Fourier dönüşümü** (Fourier transform on finite abelian groups) şöyle tanımlanır. $G$ üzerinde bu dönüşüm, bir $f : G \to \mathbb{C}$ fonksiyonunu şu $\hat f : \hat G \to \mathbb{C}$ fonksiyonuna gönderir:
$$ \hat f(\chi) = \langle \chi, f \rangle = \frac{1}{|G|} \sum_{x \in G} f(x) \, \overline{\chi(x)} . $$ {#eq:fagr-transform}
:::

::: lean def:fagr-fourier
:::

$G = \mathbb{Z}/N\mathbb{Z}$ üzerinde $\hat f(\chi_k)$ yerine $\hat f(k)$ yazarız. O zaman $\hat f(k) = \frac1N \sum_j f(j) e^{-2\pi i jk/N}$ olur. A2'nin, değerler vektörüne uygulanan @eq:fagr-unitary dönüşümü cinsinden $\hat f(k) = \frac{1}{\sqrt N} X_k$'dir. Algoritmaların $A_k$ yalın toplamları cinsinden $\hat f(k) = \frac1N A_k$'dir.

::: theorem thm:fagr-inversion (Fourier ters çevirme teoremi)
$G$ üzerindeki her $f$ fonksiyonu ve her $x \in G$ için şu geçerlidir:
$$ f(x) = \sum_{\chi \in \hat G} \hat f(\chi) \, \chi(x) . $$ {#eq:fagr-inversion}
:::

::: proof
Karakterler bir taban oluşturur, dolayısıyla $c_\psi$ sayılarıyla $f = \sum_\psi c_\psi \psi$'dir. $\chi$ ile iç çarpımını alın: ortogonallik gereğince $\hat f(\chi) = \langle \chi, f \rangle = \sum_\psi c_\psi \langle \chi, \psi \rangle = c_\chi$ olur.
:::

::: lean thm:fagr-inversion
:::

::: theorem thm:fagr-plancherel (Plancherel özdeşliği)
$G$ üzerindeki bütün $f, g$ fonksiyonları için şunlar geçerlidir:
$$ \frac{1}{|G|} \sum_{x \in G} \overline{f(x)} \, g(x) = \sum_{\chi \in \hat G} \overline{\hat f(\chi)} \, \hat g(\chi) , \qquad \frac{1}{|G|} \sum_{x \in G} |f(x)|^2 = \sum_{\chi \in \hat G} |\hat f(\chi)|^2 . $$ {#eq:fagr-plancherel}
:::

::: proof
$f$ ve $g$'yi @eq:fagr-inversion ile açın. Sol taraf $\langle f, g \rangle = \sum_{\chi, \psi} \overline{\hat f(\chi)} \hat g(\psi) \langle \chi, \psi \rangle$'dir ve ortogonallik gereğince yalnızca $\psi = \chi$ olan terimler kalır. İkinci formül $g = f$ durumudur.
:::

::: lean thm:fagr-plancherel
:::

::: example ex:fagr-four (Dört nokta)
$\mathbb{Z}/4\mathbb{Z}$ üzerinde $j = 0, 1, 2, 3$ için $f(j) = j + 1$ olsun. O zaman $\hat f = \big( \frac52, \frac{-1 + i}{2}, -\frac12, \frac{-1 - i}{2} \big)$, yani Kısım 9.1'deki $X$ vektörünün yarısıdır. $|f|^2$'nin ortalaması $\frac{1 + 4 + 9 + 16}{4} = \frac{15}{2}$'dir ve $\sum_k |\hat f(k)|^2 = \frac{25}{4} + \frac12 + \frac14 + \frac12 = \frac{15}{2}$'dir. $j = 1$'de ters çevirme $\frac52 + \frac{-1 + i}{2} i + \frac12 + \frac{-1 - i}{2}(-i) = 3 - \frac12 - \frac12 = 2$ verir.
:::

Bir nokta kütlesi dönüşümün iki yüzünü gösterir. $\delta_a$, $a$'da $1$, başka yerlerde $0$ olsun. O zaman $\hat \delta_a(\chi) = \frac{1}{|G|} \overline{\chi(a)}$'nın modülü her $\chi$'de aynıdır ve ters çevirme, ortogonalliğin ikinci biçimini verir:
$$ \frac{1}{|G|} \sum_{\chi \in \hat G} \overline{\chi(a)} \, \chi(x) = \begin{cases} 1 & \text{eğer } x = a , \\ 0 & \text{diğer durumlarda.} \end{cases} $$ {#eq:fagr-dual-orthogonality}

## Evrişim

::: definition def:fagr-convolution ($G$ üzerinde evrişim)
$G$ üzerindeki iki $f, g$ fonksiyonunun evrişimi şudur:
$$ (f * g)(x) = \frac{1}{|G|} \sum_{y \in G} f(x - y) \, g(y) . $$ {#eq:fagr-convolution}
:::

::: lean def:fagr-convolution
:::

Çember üzerinde olduğu gibi (@thm:fser-convolution) bu, $f$'nin ötelemelerinin $g(y)$ ağırlıklarıyla bir ortalamasıdır.

::: proposition prop:fagr-convolution (Evrişim bir çarpıma dönüşür)
$f, g$, $G$ üzerinde fonksiyonlar, $a \in G$ ve $\chi \in \hat G$ olsun.

1. $x \mapsto f(x - a)$'nın dönüşümünün $\chi$'deki değeri $\overline{\chi(a)} \hat f(\chi)$'dir.
2. $\widehat{f * g}(\chi) = \hat f(\chi) \, \hat g(\chi)$. Demek ki $f * g = g * f$ olur.
3. $\widehat{fg}(\chi) = \sum_{\psi \in \hat G} \hat f(\psi) \, \hat g(\chi \overline{\psi})$.
:::

::: proof
1. $\frac{1}{|G|} \sum_x f(x - a) \overline{\chi(x)}$'te $x = u + a$ koyun. $\overline{\chi(u + a)} = \overline{\chi(u)} \, \overline{\chi(a)}$ olduğundan toplam $\overline{\chi(a)} \hat f(\chi)$'dir.
2. $f * g$ fonksiyonu, $f(\,\cdot - y)$ ötelemeleriyle $g(y)$'nin çarpımlarının $y$ üzerinden ortalamasıdır. Dönüşüm doğrusaldır, dolayısıyla 1. madde $\widehat{f * g}(\chi) = \frac{1}{|G|} \sum_y g(y) \overline{\chi(y)} \hat f(\chi) = \hat f(\chi) \hat g(\chi)$ verir. $f$ ve $g$ yer değiştirdiğinde sağ taraf değişmez ve ters çevirme gereğince dönüşüm fonksiyonu belirler.
3. Ters çevirme gereğince $fg = \sum_\psi \hat f(\psi) \, \psi g$'dir. $\psi g$'nin dönüşümünün $\chi$'deki değeri $\langle \chi, \psi g \rangle = \langle \chi \overline{\psi}, g \rangle = \hat g(\chi \overline{\psi})$'dir.
:::

::: lean prop:fagr-convolution
:::

## Dualin duali

Bir $x \in G$ elemanı $\hat G$ üzerinde bir fonksiyon, $e_x(\chi) = \chi(x)$ değerlendirmesini verir. Bunun modülü $1$'dir ve $e_x(\chi\psi) = \chi(x)\psi(x) = e_x(\chi) e_x(\psi)$ olur. Demek ki $e_x$, $\hat G$'nin bir karakteridir.

::: theorem thm:fagr-double-dual (İkinci dual)
$x \mapsto e_x$ dönüşümü $G$'den $\hat G$'nin dual grubuna bir izomorfizmadır.
:::

::: proof
$e_{x + y}(\chi) = \chi(x + y) = \chi(x)\chi(y) = e_x(\chi) e_y(\chi)$ olduğundan bu bir homomorfizmadır. $e_x = e_y$ ise her $\chi$ için $\chi(x - y) = 1$ olur ve @thm:fagr-dual-size teoreminin son iddiası $x = y$ verir. Demek ki dönüşüm birebirdir. $G$ ve $\hat G$ için kullanılan @eq:fagr-dual-size gereğince iki grubun da $|G|$ elemanı vardır, dolayısıyla dönüşüm birebir örtendir.
:::

::: lean thm:fagr-double-dual
:::

İki kez dönüştürür ve sonucu $G$ üzerinde okursak şunu elde ederiz:
$$ \hat{\hat f}(e_x) = \frac{1}{|\hat G|} \sum_{\chi \in \hat G} \hat f(\chi) \, \overline{\chi(x)} = \frac{1}{|G|} f(-x) , $$ {#eq:fagr-twice}
çünkü $\overline{\chi(x)} = \chi(-x)$'tir ve ters çevirme $-x$'te geçerlidir. $\mathbb{Z}/N\mathbb{Z}$ üzerindeki yalın toplamlarda iki dönüşümün her biri $N$ katıdır, dolayısıyla $f$'nin iki kez alınan dönüşümü $N f(-j)$'dir.

@thm:fagr-double-dual teoremindeki izomorfizma $G$ ile birlikte gelir; hiçbir seçim yapılmaz. $G$ ve $\hat G$ grupları da izomorftur, ama bu daha az doğrudandır. Yapı teoremi, her sonlu değişmeli grubun, devirli grupların bir $\mathbb{Z}/N_1\mathbb{Z} \times \dots \times \mathbb{Z}/N_r\mathbb{Z}$ çarpımına izomorf olduğunu söyler. Burada onu yalnızca ifade ediyoruz; gruplar üzerine olan A3 cildi onu ispatlar. @prop:fagr-cyclic-characters ve @prop:fagr-product ile birlikte bu, $\hat G \cong G$ verir. İzomorfizma, $G$'nin nasıl bir çarpım olarak yazıldığına bağlıdır. Yukarıdaki ispatların hiçbiri yapı teoremini kullanmaz.

::: check chk:fagr-fourier
1. $G$'nin bir $H$ alt grubunun $4$ elemanı vardır ve $|G| = 24$'tür. $G$'nin kaç karakterinin değeri $H$'nin tamamında $1$'dir?
2. $G$'nin bir $\chi$ karakteri için $\hat \chi$ nedir?
3. Hangi $g$ fonksiyonu için bütün $f$'lerde $f * g = f$ olur?
:::

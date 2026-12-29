---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/09-coherent-sheaves/exercises.md
source_hash: "24285a98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ochr-powers-of-z {level=1}
$\mathbb{C}$ üzerinde $\mathcal{R}(z, z^2)$ demetini üreten bir bağıntı bulun. Sonra $\mathcal{R}(z^2 - z, z^2 - 1)$ için de bir tane bulun.
:::

::: exercise exr:ochr-four-sheaves {level=1}
$\mathbb{C}$ üzerindeki şu $\mathcal{O}$-modülleri demetlerinden hangileri sonlu tiplidir?

1. $0$'daki sapı $\mathbb{C}$, başka yerlerdeki sapları $0$ olan ve $f$'nin $f(0)$ ile etki ettiği demet.
2. Kutupları yalnızca $0$'da olan ve bu kutbun mertebesi en çok 2 olan meromorf fonksiyonlar.
3. Kutupları yalnızca $0$'da olan, bu kutbun mertebesi ise herhangi bir sayı olabilen meromorf fonksiyonlar.
4. $\frac1m$, $f$'nin tanım kümesinde olmak üzere, bütün $m \ge 1$ tam sayıları için $f(\frac1m) = 0$ olan $f$ holomorf fonksiyonları.
:::

::: exercise exr:ochr-line-and-point {level=1}
$\mathbb{C}^2$ üzerinde $\mathcal{F} = \mathcal{O}/(z^2, zw)$ olsun. $\mathcal{F}$'nin desteğini, $\dim \mathcal{F}(x)$ sayılarını, sıfırlayanı ve $\mathcal{F}$'nin yerel serbest olduğu noktaları bulun.
:::

::: exercise exr:ochr-row {level=1}
$(z, w) : \mathcal{O}^2 \to \mathcal{O}$ satırının koçekirdeği için ve elemanları $z$ ve $w$ olan sütunun koçekirdeği için, $\mathbb{C}^2$'nin bütün noktalarında $\dim \mathcal{F}(x)$'i bulun. İkinci demetin bir idealler demetine izomorf olduğunu gösterin.
:::

::: exercise exr:ochr-one-variable {level=2}
$\mathcal{F}$, $\mathbb{C}$'deki bir açık küme üzerinde koherent bir demet olsun. Her $a$ noktasının yakınında bir $\mathcal{O}^r \oplus \mathcal{O}/((z - a)^{m_1}) \oplus \dots \oplus \mathcal{O}/((z - a)^{m_s})$ toplamına izomorf olduğunu gösterin.
:::

::: exercise exr:ochr-agree {level=2}
$\mathcal{F}$ ve $\mathcal{G}$, $X$ üzerindeki koherent bir demetin koherent alt demetleri olsun. $\{x \in X : \mathcal{F}_x \ne \mathcal{G}_x\}$'in analitik bir küme olduğunu gösterin. Özel olarak $\mathcal{F}$ ve $\mathcal{G}$, $a$'da uyuşuyorsa $a$ yakınında da uyuşur.
:::

::: exercise exr:ochr-real-line {level=2}
$\mathbb{C}$'nin açık kümeleri üzerinde, gerçek noktalarda sıfır olan holomorf fonksiyonların demetinin saplarını bulun. Bu demet koherent midir? Bu neden @thm:ochr-cartan ile çelişmez?
:::

::: exercise exr:ochr-dual {level=2}
$\mathcal{I} \subseteq \mathcal{O}$, $\mathbb{C}^2$'de orijinin ideal demeti olsun. Her $\mathcal{I} \to \mathcal{O}$ homomorfizmasının bir fonksiyonla çarpma olduğunu, dolayısıyla $\mathcal{H}om(\mathcal{I}, \mathcal{O}) \cong \mathcal{O}$ olduğunu gösterin. $\mathbb{C}$'deki orijin için farklı olan nedir?
:::

::: exercise exr:ochr-closed-bidisc {level=2}
Kompakt bir $K$ kümesi için $\mathcal{O}(K)$, $K$ yakınında holomorf olan fonksiyonların halkası olsun. Bunların ikisi, $K$ yakınında uyuşuyorsa eşittir.

1. Kapalı bir $\bar D \subseteq \mathbb{C}$ diski için $\mathcal{O}(\bar D)$'nin bir esas ideal bölgesi olduğunu gösterin.
2. $f_1, \dots, f_q$, $0 \in \mathbb{C}^2$ yakınında holomorf olsun. Merkezi $0$ olan, istediğimiz kadar küçük öyle kapalı $K$ bidiskleri olduğunu gösterin ki $f_i$'lerin bütün $a \in \mathcal{O}(K)^q$ bağıntılarının modülü sonlu üreteçli olsun. Bölüm 10'u kullanmayın.
:::

::: exercise exr:ochr-torsion {level=2}
$\mathcal{F}$, $X$ üzerinde koherent olsun. *Burulma* $\mathcal{T}(\mathcal{F})$ şu $s$ kesitlerinden oluşur: her $x$ için $hs_x = 0$ ve $h \ne 0$ olan bir $h \in \mathcal{O}_x$ vardır. $\mathcal{T}(\mathcal{F})$'nin, $\mathcal{F}$'den $\mathcal{H}om(\mathcal{H}om(\mathcal{F}, \mathcal{O}), \mathcal{O})$'ya giden ve $s$'yi $\varphi \mapsto \varphi(s)$'ye gönderen homomorfizmanın çekirdeği olduğunu gösterin. Demek ki koherenttir.
:::

::: exercise exr:ochr-no-zeros {level=2}
$f_1, \dots, f_m \in \mathcal{O}(X)$'in ortak sıfırı olmasın.

1. $\mathcal{O}_X$'i ürettiklerini gösterin.
2. $\sum_i g_if_i = 1$ olan $g_i \in \mathcal{O}(X)$'ler her zaman var mıdır? $\mathbb{C}^2 \setminus \{0\}$ üzerinde $z$ ve $w$'yi alın.
:::

::: exercise exr:ochr-double-line {level=2}
$L$, $\mathbb{C}^2$ üzerindeki $(z^2)$ ideal demetinin yerel modeli, bir *çift doğru* olsun.

1. $\mathcal{O}_{L, 0}$'daki her filizin, tam olarak bir $g, h \in \mathcal{O}_1$ ikilisiyle, $g(w) + z \, h(w)$ olduğunu gösterin ve böyle iki filizin çarpımını yazın.
2. $F : L \to \mathbb{C}$, $w$ ile verilsin. $F_\ast\mathcal{O}_L$'yi ve $\nu$'yü bulun.
3. $L$ üzerindeki $g(w) + z \, h(w)$ fonksiyonunun değeri hangi $g, h$ için her noktada $0$'dır?
:::

::: exercise exr:ochr-fiber-program {level=2 compute=true}
$I \subseteq \mathcal{O}_n$ bir ideal ve $c_N = \dim_{\mathbb{C}} \mathcal{O}_n/(I + \mathfrak{m}_n^N)$ olsun.

1. $c_N = c_{N + 1}$ ise $\dim_{\mathbb{C}} \mathcal{O}_n/I = c_N$ olduğunu gösterin.
2. Katsayıları rasyonel olan polinomlar için $c_N$'yi doğrusal cebirle bulan bir program yazın.
3. $\mathbb{C}^2$'den $\mathbb{C}^2$'ye $(z^2, w^2)$, $(z^2 - w, w^2 - z)$ ve $(z^2 - w^3, zw)$ dönüşümleri için $\nu(0)$'ı, ikincisi için de $\nu(-\frac14, -\frac14)$'ü bulun.
:::

::: exercise exr:ochr-maximal-powers {level=2}
$m \ge 1$ ve $I = (z^m, z^{m - 1}w, \dots, w^m) \subseteq \mathcal{O}_2$ olsun. $\mathcal{O}_2/I$'nın bir serbest çözülümünü ve @thm:ochr-syzygies teoremindeki $p_i$ sayılarını bulun.
:::

::: exercise exr:ochr-real-umbrella {level=3}
$\mathcal{A}$, $\mathbb{R}^3$ üzerindeki gerçek analitik fonksiyonların demeti ve $f = x^2 - y^2z$ olsun. $\mathcal{J} \subseteq \mathcal{A}$, @fig:ochr-real içindeki $A = \{f = 0\}$ gerçek şemsiyesi üzerinde sıfır olan fonksiyonların demeti olsun.

1. $\mathcal{J}_0 = (f)$ olduğunu gösterin. *İpucu:* $(sy, y, s^2)$ noktaları $A$'dadır.
2. $c < 0$ olmak üzere $a = (0, 0, c)$ için $\mathcal{J}_a$'yı bulun.
3. $\mathcal{J}$'nin sonlu tipli olmadığını gösterin.
:::

::: figure fig:ochr-real {fig=n15-ochr-real width=0.6}
$x^2 = y^2z$ gerçek şemsiyesi. $z < 0$ için ona, $a$ gibi noktalarıyla, yalnızca $z$-ekseni aittir.
:::

::: exercise exr:ochr-normalization {level=3}
$A = \{w^2 = z^3\} \subseteq \mathbb{C}^2$ ve $F : \mathbb{C} \to A$, $F(t) = (t^2, t^3)$ olsun. $F_\ast\mathcal{O}_{\mathbb{C}}$'ye $\mathbb{C}^2$ üzerinde bir demet olarak bakın.

1. $F$'nin sonlu olduğunu ve $F_\ast\mathcal{O}_{\mathbb{C}}$'nin, @eq:ochr-cusp-matrix içindeki $M$ matrisinin koçekirdeği olduğunu gösterin.
2. $\mathcal{O}_A \to F_\ast\mathcal{O}_{\mathbb{C}}$'nin koçekirdeğinin $0$'daki sapının $\mathbb{C}$, başka yerlerdeki saplarının $0$ olduğunu gösterin.
:::

::: exercise exr:ochr-noetherian {level=4}
$K = \{|z_1| \le r_1, \, |z_2| \le r_2\} \subseteq \mathbb{C}^2$ olsun ve $R = \mathcal{O}(K)$, @exr:ochr-closed-bidisc alıştırmasındaki gibi olsun. $R$'nin bir Noether halkası olduğunu gösterin. Bölüm 10'un bir sonucunu kullanabilirsiniz. *Koherent bir demetin $K$ yakınındaki $s_1, \dots, s_m$ kesitleri onu $K$'nin bütün noktalarında üretsin. O zaman $K$ yakınındaki her kesit, $c_i \in R$ ile, $\sum_i c_is_i$'dir.* Adımlar bizimdir.

1. $I_1 \subseteq I_2 \subseteq \dots$, $R$'nin sonlu üreteçli idealleri olsun. Bütün $k \ge k_0$'lar ve bütün $x \in K$'ler için $I_k\mathcal{O}_x = I_{k_0}\mathcal{O}_x$ olan bir $k_0$ bulmak yeterlidir.
2. $0 \ne f \in I_1$ ve $A = \{f = 0\}$ olsun. O zaman $E = K \cap \operatorname{Sing} A$ sonludur ve $(A \cap K) \setminus E$'nin yalnızca sonlu sayıda bağlantılı bileşeni vardır. *İpucu:* $A$'nın, parametresi $t$ olan bir dalında $|z_i(t)| = r_i$ yaylarına bakın.
3. $x \in (A \cap K) \setminus E$'de $t = 0$, $A$'nın indirgenmiş bir denklemi olsun. O zaman $I_k\mathcal{O}_x = t^{m_k(x)}\mathfrak{a}$'dır; burada $\mathfrak{a}$ ya $\mathcal{O}_x$'tir ya da koboyutu sonludur. $m_k(x)$ sayısı her bağlantılı bileşen üzerinde sabittir.
4. Büyük $k$ için $I_k\mathcal{O}_x$ idealleri, $K$'nin sonlu sayıda noktası dışında bütün noktalarında sabittir.
:::

::: exercise exr:ochr-lean {level=2 lean=true}
$R$ bir değişmeli halka olsun. $R$ üzerindeki bir $M$ modülü sonlu üreteçliyse ve her $R^n \to M$ doğrusal dönüşümünün çekirdeği sonlu üreteçliyse *koherenttir*. Koherent modüller arasındaki bir doğrusal dönüşümün çekirdeğinin koherent olduğunu Lean'de ispatlayın. Bu, @thm:ochr-serre teoreminin hangi kısmıdır?
:::

## Konuşalım

- **Öğretin.** Bir arkadaşınıza “her noktada sonlu üreteçli” ile “her noktanın yakınında sonlu üreteçli” arasındaki farkı açıklayın. @fig:ochr-relations içindeki iki tarafı kullanın.
- **Tartışın.** $z \mapsto z^2$'nin $0$ üzerindeki lifi, iki kez sayılan bir noktadır. İşinizde nerede çözümleri katlılıklarıyla sayıyorsunuz ve katlılıklar olmasa ne ters giderdi?
- **Proje.** Bu bölümün programını, $\mathbb{Q}[z_1, z_2, z_3]$ üzerinde bir matrisle verilen modüllere genişletin ve düzlemdeki üç ya da dört noktanın idealleri için $p_i$ sayılarını hesaplayın.

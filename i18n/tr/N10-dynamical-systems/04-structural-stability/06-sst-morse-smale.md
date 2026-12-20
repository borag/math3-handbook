---
title: Morse-Smale sistemleri
source: content/N10-dynamical-systems/04-structural-stability/06-sst-morse-smale.md
source_hash: "2524ef23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzey üzerinde kararlı bir akışın sonlu sayıda denge noktası ve periyodik yörüngesi vardır, bunların hepsi hiperboliktir ve eyer bağlantısı yoktur. Daha yüksek boyutlarda bir kararlı manifold ile bir kararsız manifold, transversal olarak kesişmeleri koşuluyla, kırılganlık yaratmadan kesişebilir. Bu kısım koşulları genel olarak verir, bunları simit üzerindeki bir gradyan akışı için kontrol eder ve kararlı sistemlerin yine de neden karmaşık olabileceğini açıklar.

## Koşullar

::: definition def:sst-morse-smale (Morse-Smale sistemi)
Kompakt bir yüzey ya da $\mathbb{R}^n$ içindeki kompakt bir bölge üzerindeki bir akış aşağıdaki koşulları sağlıyorsa bu akışa **Morse-Smale sistemi** (Morse-Smale system) denir:

1. gezgin olmayan noktaları, sonlu sayıda denge noktasının ve periyodik yörüngenin noktalarıdır ve bunların hepsi hiperboliktir;
2. bunlardan herhangi ikisi için, birincinin kararsız manifoldu ile ikincinin kararlı manifoldu her ortak noktada transversal olarak (@def:stm-transverse) kesişir.

Bir difeomorfizma, denge noktaları ve periyodik yörüngeler yerine sonlu sayıda hiperbolik periyodik nokta için aynı koşullar sağlanıyorsa Morse-Smale sistemidir.
:::

Bir yüzey üzerinde 2. koşul, eyer bağlantısının bulunmadığını söyler. Gerçekten de bir eyerin kararsız manifoldu ve bir eyerin kararlı manifoldu birer eğridir. Bunlar bir $x$ noktasında kesişirse $x$'in yörüngesini içerirler. O zaman ikisi de $x$ noktasında vektör alanına teğettir, dolayısıyla teğet doğruları çakışır ve düzlemi germez. Kararsız bir eğrinin bir çukurun açık çekim havzasına girmesi gibi öteki kesişmeler transversaldir. Yani kompakt yönlendirilebilir bir yüzey üzerinde @thm:sst-peixoto teoreminin koşulları tam da akışın Morse-Smale olduğunu söyler. @thm:sst-interval teoremindeki difeomorfizmalar, bir aralığın artan Morse-Smale difeomorfizmalarıdır.

## Gradyan akışları

$V$, simit üzerinde $C^2$ bir fonksiyon olsun, yani $\mathbb{R}^2$ üzerinde, her değişkene göre periyodu $1$ olan bir fonksiyon. Gradyan akışı, @def:lyap-gradient-system tanımındaki gibi $x' = -\nabla V(x)$ denklemidir. Bir çözüm boyunca $\frac{d}{dt} V(x(t)) = -|\nabla V(x(t))|^2$ olur; dolayısıyla $V$, denge noktaları olan kritik noktalar dışında kesin olarak azalır. Bir kritik noktadaki doğrusallaştırma $-\operatorname{Hess} V$ matrisidir, yani gerçek özdeğerleri olan simetrik bir matristir. Hesse matrisi tersinirse kritik noktaya *dejenere olmayan* kritik nokta denir; bu durumda denge noktası hiperboliktir: $V$'nin maksimumunda kaynak, minimumunda çukur, eyer noktasında eyer olur.

Bir gradyan akışında $V$ azaldığı için periyodik yörünge yoktur. Gezgin olmayan noktaları kritik noktalardır. Gerçekten de $x$ kritik değilse $V(\varphi_1(x)) < V(x)$ olur ve süreklilik gereğince $x$'in öyle bir $U$ komşuluğu vardır ki her $y \in U$ için $V(\varphi_1(y)) < \inf_U V$ olur. $V$ yörüngeler boyunca azaldığı için her $t \ge 1$ için $\varphi_t(U)$ kümesi $U$ ile kesişmez. Yani kritik noktaları dejenere olmayan bir gradyan akışı 1. koşulu sağlar ve kararlı ve kararsız manifoldları transversal olarak kesişiyorsa Morse-Smale olur.

::: example ex:sst-torus-gradient (Simit üzerinde bir gradyan akışı)
Simit üzerinde $V(x, y) = \cos 2\pi x + \cos 2\pi y$ olsun. Gradyan akışı şudur:
$$ x' = 2\pi \sin 2\pi x , \qquad y' = 2\pi \sin 2\pi y . $$ {#eq:sst-torus-flow}
Kritik noktalar, $\sin 2\pi x = \sin 2\pi y = 0$ olan noktalardır: $V = 2$ olan $(0, 0)$ maksimumu, $V = -2$ olan $(\frac12, \frac12)$ minimumu ve $V = 0$ olan $(\frac12, 0)$ ile $(0, \frac12)$ eyerleri. $(a, b)$ noktasındaki doğrusallaştırma $\operatorname{diag}(4\pi^2 \cos 2\pi a, \, 4\pi^2 \cos 2\pi b)$ matrisidir, dolayısıyla dördü de hiperboliktir. İki denklem ayrıdır ve $\tan \pi x(t) = e^{4\pi^2 t} \tan \pi x(0)$ olur, bu yüzden yörüngeler $\tan \pi y = k \tan \pi x$ eğrileridir.

$(\frac12, 0)$ eyerinde $x$ yönü büzülür ve $y$ yönü genişler. Kararsız manifoldu, minimum çıkarılmış $x = \frac12$ çemberidir. Kararlı manifoldu da maksimum çıkarılmış $y = 0$ çemberidir. $(0, \frac12)$ eyeri için roller değişir: kararsız manifold $y = \frac12$ çemberi, kararlı manifold $x = 0$ çemberidir ve ikisinde de minimum ile maksimum çıkarılmıştır. Her eyerin kararsız manifoldu, öbür eyerin kararlı manifoldunu kesmez. Diğer her kesişme, minimumun açık kararlı kümesiyle ya da maksimumun açık kararsız kümesiyledir. Yani akış Morse-Smale'dir (@fig:sst-morse-smale).
:::

::: figure fig:sst-morse-smale {fig=n10-sst-morse-smale width=0.55}
Simit üzerinde $V = \cos 2\pi x + \cos 2\pi y$ fonksiyonunun @eq:sst-torus-flow gradyan akışı. Karşılıklı kenarları yapıştırılmış birim kare üzerinde çizilmiştir. Dört köşe tek bir noktadır, yani maksimumdur (açık nokta). Merkez ise minimumdur (nokta). $(\frac12, 0)$ ve $(0, \frac12)$ eyerlerinin kararsız manifoldları $x = \frac12$ ve $y = \frac12$ doğrularıdır (vurgulu). Kararlı manifoldları kenarlardır (kesik çizgi). Gri yörüngeler maksimumdan minimuma gider.
:::

Her gradyan akışı Morse-Smale değildir. Dönel bir simidi bir masanın üzerine dik olarak koyun ve $V$ yükseklik olsun. Dört kritik noktası simidin altı ile üstü ve deliğin altı ile üstüdür. Delikteki iki kritik nokta eyerdir ve deliğin iç çemberi, üstteki eyerden alttakine inen iki yörüngeden oluşur. Bunlar eyer bağlantılarıdır, dolayısıyla akış Morse-Smale değildir; simidin hafifçe eğilmesi bu bağlantıları bozar (@exr:sst-upright-torus).

## Palis ve Smale teoremi

::: theorem thm:sst-palis-smale (Morse-Smale sistemleri kararlıdır)
Kompakt bir manifold üzerindeki Morse-Smale akışı ve kompakt bir manifoldun Morse-Smale difeomorfizması yapısal kararlıdır.
:::

Teorem Palis ve Smale'e aittir [@palis1970] ve burada ispatsız verilmiştir. İspat, Peixoto'nun @thm:sst-peixoto için verdiği ispatı genişletir. Her denge noktası ve periyodik yörünge yakınında Hartman-Grobman teoremi bir eşleniklik verir. Transversallik, yakındaki bir sistemin manifoldları da transversal kaldığından, bu eşlenikliği kararlı ve kararsız manifoldlar boyunca kaynaklardan çukurlara doğru genişletmeyi sağlar. Düzlemde ve yönlendirilebilir yüzeylerde Morse-Smale akışları, Peixoto teoremi gereğince yoğundur.

Daha yüksek boyutlarda yoğun değildirler ve kararlı sistemler çok daha karmaşık olabilir. Kedi dönüşümü @thm:sst-cat-map gereğince yapısal kararlıdır, ama periyodik noktaları yoğundur; bu yüzden her nokta gezgin olmayan bir noktadır ve dönüşüm Morse-Smale değildir. Her noktada hiperbolik olan bir difeomorfizmanın en basit örneğidir. Anosov [@anosov1967], negatif eğrilikli yüzeylerin geodezik akışları da dahil olmak üzere, bu türden bütün difeomorfizmaların ve akışların yapısal kararlı olduğunu ispatladı. Transversal bir homoklinik nokta (@sec:stm-homoclinic) bir dönüşümün küçük bir değişikliğinde varlığını korur. Bölüm 9, bu noktanın yakınında sonsuz sayıda periyodik noktası olan bir at nalı bulunduğunu gösterir. Yani transversal bir homoklinik noktası olan dönüşümler açık bir küme oluşturur ve hiçbiri Morse-Smale değildir. Smale'in tarama makalesi [@smale1967], kararlılığın koşulu olarak sonluluğu değil, gezgin olmayan noktalar kümesinin hiperbolikliğini önerdi. Bu program, sonraki on yıllarda alana yön verdi.

::: check chk:sst-morse-smale
1. Simit üzerinde $V(x, y) = \cos 2\pi x$ fonksiyonunun kritik noktalarını bulun. Dejenere olmayan noktalar mıdır?
2. @eq:sst-torus-flow için $(\frac14, \frac14)$ noktasından hangi yörünge geçer ve nerede başlayıp nerede biter?
3. Bir çukur ile bir kaynak, @def:sst-saddle-connection anlamında neden hiçbir zaman bir eyer bağlantısı oluşturamaz?
:::

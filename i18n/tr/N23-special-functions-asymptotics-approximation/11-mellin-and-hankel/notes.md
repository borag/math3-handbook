---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/notes.md
source_hash: "4a935149"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dönüşüm adını, 1854'ten 1933'e kadar yaşamış Finlandiyalı matematikçi Hjalmar Mellin'den alır. Riemann onu daha önce, zeta fonksiyonu üzerine yazısında kullanmıştı [@flajoletgourdondumas1995]. Mellin 1910'da çalışmasının bir özetini verdi; ana örnekleri gama fonksiyonları ve hipergeometrik fonksiyonlardı [@mellin1910; @watson1922, Kısım 6.5].

De Bruijn ve Knuth yöntemi algoritmaların analizine getirdiler. Düzlemsel bir ağacın ortalama yüksekliği, $d(n)$ bölen fonksiyonunu ve $e^{-x^2}$ taban fonksiyonunu içeren bir toplama götürür. Bir sıralama yönteminin maliyeti, @ex:melh-binary içindeki $B(x)$ gibi toplamlara götürür. $B(x)$ toplamı, rastgele bir bit dizisindeki en uzun kesintisiz birler dizisine aittir. Flajolet, Gourdon ve Dumas 1995'te böyle örnekleri topladılar ve genel yöntemi, terimlerle kutuplar arasındaki sözlükle birlikte verdiler [@flajoletgourdondumas1995].

Ramanujan ana teoremini 1913'te, Madras Üniversitesi'ne verdiği ilk üç aylık raporda yazdı. Rapor yayımlanmadı. Hardy teoremi Ramanujan üzerine derslerinde sundu ve onu, @eq:melh-ramanujan-bound sınırını sağlayan fonksiyonlar için, rezidülerle ispatladı. Carlson teoremiyle ilişkisini de gördü [@olafssonpasquale2012].

Hankel, Bessel fonksiyonlu Fourier integralleri üzerine yazısını 1869'da yazdı ve yazı 1875'te yayımlandı [@hankel1875]. Orada ters dönüşümü, Fourier-Bessel serilerinin bir limit durumu olarak elde etti. Watson onu gerçek $\nu \ge -\frac12$ mertebeleri ve sınırlı değişimli fonksiyonlar için ispatladı [@watson1922, Kısım 14.3 ve 14.4]. @prop:melh-lipschitz içindeki integrali Lipschitz 1859'da yayımladı [@watson1922, Kısım 13.2]. Weber'in @eq:melh-weber formülü 1868 tarihlidir [@watson1922, Kısım 13.31]. Weber 1873'te @prop:melh-disc içindeki integralleri, elektrik yüklü dairesel bir diskin potansiyeline bağladı [@watson1922, Kısım 13.42].

## Buradan nereye

T3 cildi, fonksiyonel denklemi olan Dirichlet serilerini inceler. @exr:melh-eta içindeki gibi, dönüşümün bir simetrisi ile fonksiyonun bir simetrisi orada aynı olgudur. Düşey bir doğru üzerindeki ters dönüşüm, $\sum_{n \le x} a_n$ toplamlarının incelenmesinde de alışılmış ilk adımdır.

Bir kamada, $r$ kenara olan uzaklık olmak üzere, $r^s \cos s\theta$ harmonik fonksiyonları Laplace denkleminin elemanter çözümleridir. Demek ki $r$'ye göre Mellin dönüşümü bir kamadaki problemleri çözer, Fourier dönüşümünün bir şeritteki problemleri çözdüğü gibi. Hankel dönüşümü aynı işi, @ex:melh-layers gibi, bir eksen çevresinde simetrisi olan problemler için yapar. Optikte, yuvarlak bir merceğin çok gerisindeki dalga, mercekteki dalganın 0. mertebeden Hankel dönüşümüdür.

$x = e^{-t}$ değişken değiştirmesi $f^*(s)$'yi, integrali bütün $\mathbb{R}$ üzerinde olmak üzere, $f(e^{-t})$'nin Laplace dönüşümü yapar. Demek ki Bölüm 10'un, 0'ın bir yanıyla ilgili her teoreminin, $(0, 1)$ üzerindeki bir fonksiyonun Mellin dönüşümü için bir biçimi vardır.

## Başka kitaplar

[@flajoletgourdondumas1995] makalesi, ilk yarı için en iyi sonraki adımdır. Az ön hazırlık ister ve kombinatorikten ve sayı teorisinden birçok örnek içerir. [@titchmarsh1937] monografisi Mellin ve Hankel dönüşümlerini Fourier dönüşümünün yanında ele alır. Bessel fonksiyonlu integraller için ana kaynak hâlâ [@watson1922] kitabıdır. Orada Bölüm 13, 0'dan $\infty$'a integralleri, Bölüm 14 ise Hankel'in ardışık integralini içerir. [@olafssonpasquale2012] makalesi ana teoremin kısa bir anlatımıyla başlar ve onu simetrik uzaylara genişletir.

Mathlib'de [@mathlib2026] Mellin dönüşümü (`mellin`), yakınsaklık şeridiyle, $\lambda x$, $x^p$ ve $x^c f(x)$ için kurallarla ve ters dönüşüm teoremiyle (`mellinInv_mellin_eq`) birlikte vardır. Üstel fonksiyonların bir toplamının dönüşümü (`hasSum_mellin`) ve onunla zeta fonksiyonunun fonksiyonel denklemi de vardır. Bir açılımı kutuplara götüren bir teorem, Ramanujan ana teoremi ve Hankel dönüşümü bulamadık.

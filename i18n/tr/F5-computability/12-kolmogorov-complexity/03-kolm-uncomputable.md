---
title: Karmaşıklık hesaplanabilir değildir
source: content/F5-computability/12-kolmogorov-complexity/03-kolm-uncomputable.md
source_hash: "ce70ebd6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Berry paradoksu “on dokuz hecenin altında adlandırılamayan en küçük tam sayıyı” ister. Bu ifade on sekiz hecelidir, yani bu tam sayıyı on dokuz hecenin altında adlandırır. Russell paradoksu 1908'de yayımladı ve onu Oxford'daki Bodleian Kütüphanesi'nden G. G. Berry'ye atfetti [@russell1908]. “Adlandırılabilir” bir ispat için fazla belirsizdir ama “$\ell$ uzunluğundaki bir program tarafından yazdırılan” belirsiz değildir ve paradoks bir teorem hâline gelir.

::: theorem thm:kolm-uncomputable ($C$ hesaplanabilir değildir) {lean="none: the proof needs a machine that searches for strings of high complexity, and it is long"}
$g$, dizgilerden $\mathbb{N}$'ye giden ve her $x$ için $g(x) \le C(x)$ olan tam hesaplanabilir bir fonksiyon olsun. O zaman $g$ sınırlıdır. Özel olarak $C$ hesaplanabilir değildir.
:::

::: proof
$g$'nin sınırsız olduğunu varsayalım. $B$ makinesi, $p$ girdisinde $L = \mathrm{num}(p)$ alsın, $x$ dizgilerini sırayla gezsin ve $g(x) > L$ olan ilk $x$'i yazdırsın. $g$ tam ve sınırsız olduğundan $B$ tamdır. $x_L = B(\mathrm{str}(L))$ olsun. O zaman şu eşitsizlikler sağlanır:
$$ L < g(x_L) \le C(x_L) \le C_B(x_L) + c_B \le |\mathrm{str}(L)| + c_B \le \log_2(L + 1) + c_B $$
Bunlar @thm:kolm-invariance gereğince geçerlidir. Bu zincir $L \ge \log_2(L + 1) + c_B$ olduğunda bozulur ve bu koşul yeterince büyük her $L$ için sağlanır. Demek ki $g$ sınırlıdır. @thm:kolm-incompressible gereğince $C$'nin kendisi sınırsızdır, bu yüzden hesaplanabilir değildir.
:::

$B$ makinesi paradoksun kendisidir: karmaşıklığı $L$'nin üstünde olan bir dizgi yazdırır ve programı yaklaşık $\log_2 L$ bitliktir. @fig:kolm-berry içindeki resim eşitsizliğin iki tarafını gösterir.

::: figure fig:kolm-berry {fig=f5-kolm-berry width=0.9}
Solda: $g(x) > L$ olan ilk $x$ dizgisini arayan program; $B$'nin kodundan ve ikili düzende yazılmış $L$ sayısından oluşur. Sağda: $L$ doğrusu ve $c_B$'nin bir değeri için $\log_2(L + 1) + c_B$ eğrisi. Kesişim noktaları $L_B$'nin ötesinde bulunan dizgi için $C(x) > L$ olurdu ve $L$'den kısa bir betimlemesi olurdu.
:::

Demek ki hiçbir program $C$'nin büyüyen bir alt sınırını hesaplayamaz. Üst sınırlar başka bir konudur. $U$'yu bütün kısa programlarda aynı anda çalıştırın. Biri $x$ çıktısıyla durduğunda, onun uzunluğu $C(x)$ için bir üst sınırdır.

::: proposition prop:kolm-from-above ($C$ yukarıdan hesaplanabilirdir) {lean="none: the proof is long and is left to a later pass"}
$c$, @prop:kolm-upper içindeki sabit olsun. $C_s(x)$, $|p| \le |x| + c$ olup $U$'nun $s$ adım içinde $x$ çıktısıyla durduğu $p$ programları üzerinden en küçük $|p|$ olsun; böyle program yoksa $C_s(x) = |x| + c$ olsun. O zaman $C_s(x)$, $s$ ve $x$ cinsinden hesaplanabilir, $s$ ile artmaz ve $C(x) = \lim_{s \to \infty} C_s(x)$ olur. Dolayısıyla:

1. $C$, $\mathrm{num}(x)$'in bir fonksiyonu olarak limitte hesaplanabilirdir (@def:ahier-limit-computable);
2. $\{ (x, L) : C(x) \le L \}$ kümesi, eşleme fonksiyonu (@alg:rgm-pair) aracılığıyla $(\mathrm{num}(x), L)$ ikililerinin kümesi olarak h.s.'dir ve $C(x) < |x|$ olan $x$ dizgilerinin kümesi de öyledir.
:::

::: proof
$|p| \le |x| + c$ olan $p$ programları sonludur ve $U$'nun $s$ adımlık bir çalışması bir hesaplamadır. Daha çok adım daha çok durma sağlar, bu yüzden $C_s(x)$ artmaz. $x$'in en kısa betimlemesinin uzunluğu en çok $|x| + c$'dir ve çalışması bir $s_0$ adım içinde durur, bu yüzden $s \ge s_0$ için $C_s(x) = C(x)$ olur. Madde 2 için, $C(x) \le L$ ancak ve ancak bir $s$ için $C_s(x) \le L$ ise sağlanır; bu, @thm:cenum-equivalent-forms içindeki 4. biçimdir. $C(x) < |x|$ olan $x \ne \varepsilon$ dizgileri, $(x, |x| - 1)$ ikilisi bu kümede olanlardır ve $\varepsilon$ bunlardan biri değildir.
:::

Her $C_s(x)$ tahmini yalnızca aşağı inebilir, ama hiçbir program, tahminin limitine ne zaman ulaştığını bilemez. @exr:kolm-immune gereğince $C(x) < |x|$ olan $x$ dizgileri doğal bir basit küme oluşturur (@def:tdeg-simple).

::: check chk:kolm-uncomputable
1. @thm:kolm-uncomputable ispatında $g$'nin tam olması nerede kullanılıyor?
2. $x \mapsto \min(C(x), 5)$ hesaplanabilir mi? Cevabınız @thm:kolm-uncomputable ile çelişiyor mu?
3. $\{ x : C(x) \ge |x| \}$ karar verilebilir mi? H.s. midir?
:::

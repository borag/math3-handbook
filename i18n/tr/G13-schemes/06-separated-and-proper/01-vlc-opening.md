---
title: "Limitler"
source: content/G13-schemes/06-separated-and-proper/01-vlc-opening.md
source_hash: "e9623d3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hareketli bir nokta bir morfizmadır

$k$ bir cisim olsun. Afin doğru üzerinde hareket eden bir nokta $t$ zamanının bir fonksiyonudur, örneğin $t \mapsto t^2$ ya da $t \mapsto 1/t$. Yalnızca $0$'a yakın anlarla ilgileniyoruz. Bu yüzden polinomların oranları olan fonksiyonları alırız ve $0$'da bir kutba izin veririz. Bunlar $K = k(t)$ cisminin elemanlarıdır. $0$'da kutbu olmayan fonksiyonlar $R = k[t]_{(t)}$ halkasını oluşturur. Bu, kesirler cismi $K$ olan bir [[discrete-valuation-ring|ayrık değerleme halkasıdır]].

Koordinatı $\varphi \in K$ olan bir hareketli nokta, $k[x] \to K$, $x \mapsto \varphi$ homomorfizmasıdır. Şemaların dilinde bu, bir $a : \operatorname{Spec} K \to \mathbb{A}^1_k$ morfizmasıdır. $\operatorname{Spec} R$ şemasının iki noktası vardır. Jenerik nokta $\operatorname{Spec} K$'yi taşır, kapalı nokta ise $t = 0$ anıdır. Demek ki $\operatorname{Spec} R$, $0$ anıyla birlikte $\operatorname{Spec} K$'dir.

Bu, soruya kesin bir biçim verir. $X$ bir $k$-şeması ve $a : \operatorname{Spec} K \to X$ bir $k$-morfizması olsun. $\operatorname{Spec} K \to \operatorname{Spec} R$ ile bileşkesi $a$ olan bir $c : \operatorname{Spec} R \to X$ $k$-morfizması var mıdır? Varsa, kapalı noktanın görüntüsüne $a$'nın bir *limiti* deriz. Bu tanımda hiçbir uzaklık geçmez. “$0$'ın yakını” hakkındaki tek bilgi $R$ halkasıdır, yani hangi fonksiyonların kutbu olduğunun bilgisidir.

## İki, hiç ve bir

::: example ex:vlc-three-schemes (Dört şemada tek bir hareket)
$a$, koordinatı $t$ olan nokta olsun.

1. *Afin doğru.* Bir $\operatorname{Spec} R \to \mathbb{A}^1_k$ morfizması $R$'nin bir elemanıdır. $t \in R$ olduğundan yalnız bir $c$ genişlemesi vardır ve $t = 0$'daki değeri orijindir. Koordinatı $1/t$ olan noktanın $\mathbb{A}^1_k$'de limiti yoktur, çünkü $1/t \notin R$'dir.
2. *Orijini çıkarılmış doğru.* Bu, $\operatorname{Spec} k[x, x^{-1}]$'dir. $\operatorname{Spec} R$'den çıkan bir morfizma $R$'nin bir tersinir elemanıdır. $t$ elemanı tersinir değildir, dolayısıyla $a$'nın limiti yoktur.
3. *İki orijinli doğru.* İkisi de afin doğruya izomorf olan $U_1$ ve $U_2$ parçaları vardır (@ex:schm-two-origins). Bir yerel halkanın spektrumundan çıkan bir $c$ morfizmasının görüntüsü bir afin parçanın içindedir (@eq:schm-local-in-affine). 1\. madde gereğince her parçada $a$'nın yalnız bir genişlemesi vardır. Limit $U_1$'de birinci orijin $o_1$, $U_2$'de ise ikinci orijin $o_2$'dir. Demek ki $a$'nın iki limiti vardır.
4. *Projektif doğru.* @thm:schm-local-points gereğince bir $\operatorname{Spec} R \to \mathbb{P}^1$ morfizması, $R$'nin elemanlarından oluşan, biri tersinir olan ve $R$'nin tersinir elemanları çarpanı farkıyla alınan bir $(b_0, b_1)$ ikilisidir. $(1 : t)$ ve $(1 : 1/t)$ hareketlerinin ikisi de böyle ikililerle verilir, çünkü $(1 : 1/t) = (t : 1)$'dir. $t = 0$'da $(1 : 0)$ ve $(0 : 1)$ limitlerini okuruz.
:::

4\. maddede limit biriciktir. $(b_0, b_1)$ ve $(\lambda b_0, \lambda b_1)$, $\lambda \in K^\times$ olmak üzere, aynı noktanın böyle iki ikilisi olsun. Birinci ikilide bir $b_i$ tersinirdir, dolayısıyla $\lambda = \lambda b_i/b_i$, $R$'dedir. Simetri gereğince $1/\lambda$, $R$'dedir. Demek ki $\lambda$, $R$'nin bir tersinir elemanıdır ve iki ikilinin $t = 0$'daki değeri aynıdır.

::: pitfall pit:vlc-limit-topology
Bu anlamda bir limit, Zariski topolojisinde bir limit değildir. $\mathbb{A}^1_{\mathbb{C}}$'nin Zariski topolojisinde $1, 2, 3, \dots$ dizisi her noktaya yakınsar. Limit sözcüğü burada bir noktalar dizisine değil, $\operatorname{Spec} K$'den çıkan bir morfizmaya ve bir $R$ halkasına aittir.
:::

## Sayılar için aynı soru

Bir $p$ asal sayısı için $k[t]_{(t)}$'nin yerine $\mathbb{Z}_{(p)}$'yi koyun. Bu, paydasında $p$ bulunmayan kesirlerin halkasıdır. Kesirler cismi $\mathbb{Q}$, kalan sınıfı cismi $\mathbb{F}_p$'dir. Bir $\operatorname{Spec}\mathbb{Q} \to \mathbb{A}^1_{\mathbb{Z}}$ rasyonel noktası bir rasyonel sayıdır. “$0$ anındaki değer” artık onun $p$ modülündeki kalanıdır.

$3/5$ sayısının $2$, $3$ ve $7$ modüllerinde bir kalanı vardır, $5$ modülünde ise yoktur. Projektif doğru üzerinde bu, $(5 : 3)$ noktasıdır. $5$ modülünde bu $(0 : 1)$, yani sonsuzdaki noktadır. Bütün asallar üzerindeki bu yolu Bölüm 3'ün ilk şeklinde gördünüz (@fig:schm-opening). @sec:schm-projective-points kısmının sonunda $\mathbb{P}^n$'nin bir noktasının yolu $\operatorname{Spec}\mathbb{Z}$'nin tamamı üzerinden geçiyordu. Şimdi inceleyeceğimiz özellik budur.

## İki soru

Bir $X \to S$ morfizması ve $R$ gibi bir halka için iki soru vardır.

- Bir hareketli noktanın *en çok bir* limiti mi vardır? $X$'in noktaları ikilendiğinde cevap hayırdır. Bu, ayrılmış morfizmalara götürür (@sec:vlc-separated kısmından @sec:vlc-valuative-separated kısmına kadar).
- Bir hareketli noktanın *en az bir* limiti var mıdır? $X$'in noktaları eksik olduğunda cevap hayırdır. Bu, has morfizmalara götürür (@sec:vlc-proper kısmından @sec:vlc-curves kısmına kadar).

Ayrık değerleme halkaları bütün şemalar için yetmez. Genelde, kesirler cismi $K$ olan ve her $\varphi \in K^\times$ için $\varphi$ ve $1/\varphi$'den biri $R$'de olan $R$ halkalarına ihtiyacımız vardır. Bunlar [[valuation-ring|değerleme halkalarıdır]] (@def:dede-valuation-ring). Onlar için her $\varphi$'nin kapalı noktada bir değeri vardır ya da $1/\varphi$'nin oradaki değeri $0$'dır.

::: check chk:vlc-opening
1. $\mathbb{A}^1_k$ üzerindeki $t^2 + 1$, $(t + 1)/t$ ve $t/(t + t^2)$ hareketlerinden hangilerinin limiti vardır? Onu bulun.
2. $X$, orijini çıkarılmış düzlem olsun. $(t, t^2)$ hareketinin $X$'te limiti var mıdır? Ya $(t, 1 + t)$ hareketinin?
3. $\mathbb{A}^1_k$'nin iki kopyasını $\mathbb{A}^1_k \setminus \{0\}$ boyunca $u = 1/t$ ile yapıştırın. Hangi şemayı elde edersiniz? İki orijinli doğrunun parçaları aynı olduğu hâlde, $t$ hareketinin orada neden yalnız bir limiti vardır?
4. Hangi $p$ asalları için $7/12$'nin $\mathbb{A}^1_{\mathbb{Z}}$'de bir limiti vardır? $p = 5$ için limiti bulun.
:::

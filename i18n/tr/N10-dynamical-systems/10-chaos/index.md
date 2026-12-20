---
title: Kaos, topolojik entropi ve Lyapunov üsleri
source: content/N10-dynamical-systems/10-chaos/index.md
source_hash: "bbbebc9c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1963 yılında Lorenz, küçük bir bilgisayarda bir konveksiyon modeli çalıştırdı ve modeli, üç basamağa yuvarlanmış basılı sayılardan yeniden başlattı. Yeni çalışma bir süre eskisini izledi, sonra kendi yoluna gitti. @fig:chao-opening deneyi N4'teki Lorenz sistemiyle (@eq:dep-lorenz) tekrarlıyor. İki çözüm birbirinden $10^{-8}$ uzaklıktan başlıyor. $t = 20$'ye kadar birlikte kalıyorlar, $t = 33$'ten sonra ise birbirinden bağımsız salınıyorlar. Yine de ikisi de aynı sınırlı küme üzerinde kalıyor ve ikisi de aynı iki lob arasında aynı düzensiz biçimde salınıyor.

::: figure fig:chao-opening {fig=n10-chao-opening panels=1 width=1.0}
$\sigma = 10$, $\rho = 28$ ve $\beta = \frac83$ için Lorenz sisteminin iki çözümünün $x(t)$ koordinatı: $(1, 1, 1)$ noktasından (düz çizgi) ve $(1 + 10^{-8}, 1, 1)$ noktasından (kesikli çizgi) başlayan çözümler, $0 \le t \le 40$ için, adım $0.005$ olan Runge-Kutta yöntemiyle. $t = 20$'ye kadar aralarındaki fark $10^{-4}$'ten küçüktür. Dikey çizgi, farkın ilk kez $1$'i aştığı $t = 32.5$ anını gösteriyor.
:::

Bu bölüm bu gözlemi matematiğe dönüştürüyor. Bölüm 7 ve 8'de her periyotta periyodik noktaları olan, yoğun yörüngeleri olan ve birbirinden ayrılan yörüngeleri olan dönüşümlerle karşılaştık. Burada bu özellikler kaosun bir tanımı olur ve iki sayı, bir dönüşümde ne kadar kaos bulunduğunu ölçer. Sabit bir çözünürlükte birbirinden ayırt edilebilen $n$ adımlık yörüngelerin sayısı $e^{nh}$ gibi büyür ve $h$ topolojik entropidir. Lyapunov üssü, yakın yörüngelerin ne kadar hızlı ayrıldığını ölçer. @fig:chao-opening içindeki resimde görülen hız da budur. İkisi de çadır dönüşümü için $\log 2$'dir ve ikisi de burada lojistik aile için hesaplanır. Sonra bölüm, kaotik yörüngelerin yaşadığı kümelere geçer: çeken kümeler, Lorenz ve Hénon çekicileri ve bunların kesirli boyutları. Gölgeleme lemması, açılış resminin ortaya çıkardığı bir kaygıyı yanıtlar. Her hata büyüyorsa, hesaplanmış bir yörüngeye neden güvenelim?

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Devaney'nin kaos tanımını belirtmek, geçişliliğin ve yoğun periyodik noktaların başlangıç koşullarına hassas bağımlılığı verdiğini ispatlamak ve tanımı kaydırma, çadır dönüşümü ve kedi dönüşümü için kontrol etmek;
- topolojik entropiyi ayrılmış ve geren kümelerle tanımlamak, eşlenikliğin onu koruduğunu ispatlamak ve onu dönmeler ile sonlu tipte alt kaydırmalar için hesaplamak;
- bir aralık dönüşümünün yinelemelerindeki monoton parçaları saymak ve bunlardan entropisini tahmin etmek;
- dönüşümlerin ve akışların Lyapunov üslerini matris çarpımları ve QR adımlarıyla tanımlamak ve hesaplamak;
- çeken kümeleri tuzak bölgelerinden bulmak ve Lorenz ile Hénon çekicilerini betimlemek;
- gölgeleme lemmasını kedi dönüşümü için ispatlamak ve hesaplanmış yörüngeler için ne anlama geldiğini söylemek;
- kutu sayma boyutlarını ve Kaplan ile Yorke'un boyutunu hesaplamak.

## Ön koşullar

Bölüm 1'den eşleniklik ve yarı eşleniklik (@def:orb-conjugacy, @thm:orb-conjugacy-keeps), ikiye katlama dönüşümü ve çadır dönüşümünün lojistik dönüşümle eşlenikliği (@prop:orb-tent-logistic), dönmeler (@thm:orb-irrational-rotation) ve bir çevrim boyunca türev (@prop:orb-cycle-derivative) gerekir. Bölüm 4'ten kedi dönüşümü ve ekspansifliği (@def:sst-cat-map, @prop:sst-expansive) gerekir. Bölüm 7 lojistik aileyi ve yoğurmayı (@def:logi-logistic-map, @def:logi-kneading), Bölüm 8 ise kaydırmayı ve sonlu tipte alt kaydırmaları (@thm:symb-shift, @thm:symb-growth) verir. N4'ten başlangıç koşullarına hassas bağımlılık (@def:dep-sensitive), Lorenz sistemi (@prop:dep-lorenz-bounded) ve tuzak bölgeleri (@def:pbt-trapping), N3'ten ise Cantor kümesi (@def:cpt-cantor-set) ve yinelenen fonksiyon sistemleri (@thm:cmap-hutchinson) gerekir.

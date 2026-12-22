---
title: Notlar
source: content/N4-ordinary-differential-equations/04-dependence/notes.md
source_hash: "6c602ff9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Thomas Grönwall 1919'da, bir sistemin çözümlerinin parametreye göre türevleri hakkında kısa bir not yayımladı [@gronwall1919]. Türevin var olduğunu ve varyasyonel denklemi sağladığını ispatlamak için, $0 \le z \le \int (Mz + A)$ koşulunu sağlayan bir $z$ fonksiyonu için bir lemma kullanarak fark bölümünü sınırladı. Bu lemma, bugün onun adını taşıyan eşitsizliğin ilk biçimidir. @exr:dep-gronwall-paper alıştırması onu @cor:dep-gronwall-affine sonucundan türetir.

Joseph Liouville 1838'de, keyfî sabitlerin değişimi üzerine bir not yazdı [@liouville1838]. En yüksek mertebeli türeve göre çözülmüş, $n$. mertebeden bir denklem için $x, x', \dots, x^{(n-1)}$ fonksiyonlarının başlangıç değerlerine göre türevlerinin determinantını inceledi. Bu determinantın logaritmik türevinin, sağ tarafın $x^{(n-1)}$'e göre kısmi türevi olduğunu ispatladı. Bu kısmi türev, varyasyonel denklemin matrisinin izidir. Bu yüzden onun sonucu, denklemin verdiği sistem için @thm:dep-liouville teoremidir.

Carl Runge 1895'te, kareleme için orta nokta kuralını ve yamuk kuralını, eğimleri adımın içindeki noktalardan alarak diferansiyel denklemlere genişletti [@runge1895]. Wilhelm Kutta 1901'de, bir adımda birkaç eğim kullanan yöntemler için $4$. mertebeye kadar koşulları türetti ve @prop:dep-rk4-order içindeki klasik yöntemi verdi [@kutta1901]. John Dormand ve Peter Prince 1980'de bir gömülü çift ailesi verdi. Bu ailede adım için $5$. mertebeden, hata tahmini için $4$. mertebeden bir yöntem vardır [@dormand1980].

Edward Lorenz 1963'te, alttan ısıtılan bir akışkan tabakasındaki konveksiyon modelinden elde ettiği üç denklemli bir sistemi inceledi [@lorenz1963]. Sistemin $\sigma = 10$, $\rho = 28$ ve $\beta = 8/3$ değerleriyle, yani @eq:dep-lorenz içindeki değerlerle sayısal olarak integralini aldı. Çözümlerin periyodik olmadığını ve başlangıç durumundaki küçük farkların, iki çözüm birbiriyle ilgisiz hâle gelene kadar büyüdüğünü buldu.

## Buradan nereye

Bölüm 5, değişken katsayılı doğrusal sistemleri inceler. Bu sistemler, bu bölümdeki bütün varyasyonel denklemleri kapsar. Bu sistemlerin temel matrisleri @lem:dep-det lemmasını sağlar ve ikinci mertebeden denklem için bu, @exr:dep-abel içindeki Abel formülünü verir. Bölüm 9, bir denge noktasının yakınında doğrusal olmayan bir sistemi onun doğrusallaştırmasıyla karşılaştırmak için @thm:dep-differentiable teoremini kullanır. Bu doğrusallaştırma, sabit çözüm boyunca varyasyonel denklemdir. Bölüm 10, enerjisini koruyan @eq:dep-hamilton-form içindeki Hamilton sistemlerine döner. Enerjinin kesin bir minimumunun kararlı olduğunu ama çekici olmadığını ispatlar. Bu, @prop:dep-volume içindeki alanın korunumuyla uyumludur. Bölüm 11, düzlemdeki sistemlerin faz portrelerini çizer. Orada diverjans, periyodik yörüngeleri dışlayan Bendixson ve Dulac ölçütünde yeniden karşımıza çıkar.

@sec:dep-sensitive kısmındaki Lorenz sistemi, dinamik sistemler cildinde yeniden karşımıza çıkar. O cilt, çözümleri çeken kümeleri inceler ve hataların büyümesini Lyapunov üsleriyle ölçer; hassas bağımlılık da kaosun bir tanımının bir parçası olur. Sayısal yöntemler cildi, @sec:dep-one-step ve @sec:dep-step-control kısımlarındaki yöntemleri ayrıntılı biçimde ele alır.

## Başka kitaplar

[@teschl2012, Bölüm 2] Grönwall eşitsizliğini ve başlangıç değerlerine ve parametrelere bağımlılığı ispatlar. [@teschl2012, Bölüm 3] doğrusal sistemler için Liouville formülünü ispatlar. [@hirsch2013, Bölüm 7] sürekli bağımlılığı Grönwall eşitsizliği ve varyasyonel denklemle ispatlar. [@hirsch2013, Bölüm 14] Lorenz sistemini ele alır. [@hairer1993, Bölüm I] başlangıç değerlerine bağımlılığı verir. [@hairer1993, Bölüm II] Runge-Kutta yöntemlerinin teorisini, bunların mertebe koşullarını, @thm:dep-global-error içindeki yakınsama ispatını ve adım uzunluğunun denetimini verir.

Mathlib'de Grönwall eşitsizliğinin sınırı `gronwallBound` ile verilir. `norm_le_gronwallBound_of_norm_deriv_right_le` ise türevi sınırlı bir fonksiyon için bu sınırı ispatlar; @exr:dep-lean alıştırması bunu kullanır. `dist_le_of_trajectories_ODE` teoremi, aynı denklemin iki çözümünün uzaklığını sınırlar. Bu, @eq:dep-two-starts eşitsizliğidir. `discrete_gronwall` ise ayrık biçimdir [@mathlib2026].

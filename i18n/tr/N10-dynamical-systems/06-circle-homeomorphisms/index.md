---
title: Çember homeomorfizmaları ve dönme sayısı
source: content/N10-dynamical-systems/06-circle-homeomorphisms/index.md
source_hash: "2e3cb8e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sarkaca ya da kendi ritmi olan herhangi bir osilatöre düzenli aralıklarla vurun. Osilatör iki vuruş arasında çevriminin $\omega$ kesri kadarını tamamlıyorsa ve her vuruş fazını biraz ilerletiyor ya da geciktiriyorsa, uzun vadede vuruş başına kaç çevrim tamamlar? Vuruş yokken cevap $\omega$'dır. Vuruşlar varken @fig:rotn-opening içindeki resim şunu gösteriyor: $\omega$ bütün bir aralıkta gezinirken cevap $\frac12$ rasyonel değerinde kalır. Aynısı daha küçük aralıklarda $\frac13$, $\frac25$ ve diğer her kesir için de geçerlidir. Cevabın $\omega$'ya göre grafiği, sonsuz sayıda basamağı olan bir merdivendir.

::: figure fig:rotn-opening {fig=n10-rotn-opening panels=1 width=0.8}
$x \mapsto x + \omega + \frac{1}{2\pi} \sin 2\pi x$ çember dönüşümünün $\rho$ dönme sayısının $\omega \in [0, 1]$ değerlerine göre grafiği. $\omega$'nın $1201$ değeri için, $2000$ adımlık yörüngelerden hesaplanmıştır. Fonksiyon her rasyonel değerde bir aralık boyunca sabittir: $[0.4630, 0.5370]$ üzerinde $\frac12$'ye eşittir ve $\frac13$ ile $\frac25$ değerlerindeki basamakların genişlikleri $0.0306$ ve $0.0102$'dir. $0$ ve $1$ değerlerindeki basamakların $[0, 1]$ içindeki genişliği $\frac{1}{2\pi} = 0.159$'dur.
:::

Osilatörün fazı bir çember üzerinde yaşar ve vuruş çemberin bir homeomorfizmasını tanımlar. Bu bölüm bu tür dönüşümleri inceler. Poincaré, her birine bir sayı bağladı: dönme sayısı. Bu sayı, bir yörünge boyunca ortalama dönmeyi ölçer. Bütün yörüngeler için aynıdır, koordinat değişiminde değişmez ve dinamiğin büyük bölümünü belirler. Dönme sayısı rasyonel olduğunda dönüşümün periyodik yörüngeleri vardır ve her yörünge bunlardan birine yakınsar. Dönme sayısı irrasyonel olduğunda dönüşüm, monoton bir koordinat değişimi farkıyla, bu sayı kadar bir dönme gibi davranır. Denjoy, yeterince pürüzsüz bir dönüşümün bu durumda dönmeye eşlenik olduğunu gösterdi. Bir dönüşüm ailesinde, dönme sayısı parametrenin fonksiyonu olarak bir şeytan merdiveni oluşturur. Bu, N3'teki Cantor fonksiyonuna benzer. Son kısım dönme sayısını T1'deki sürekli kesirlere bağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir çember homeomorfizmasını doğrunun artan bir dönüşümüne yükseltmek; Arnold ailesindeki ve N4'teki Prüfer açısındaki çember homeomorfizmalarını tanımak;
- dönme sayısının var olduğunu ispatlamak, onu en çok $1/n$ hatayla hesaplamak ve eşleniklik altında değişmezliğini ve sürekliliğini kullanmak;
- $p/q$ rasyonel dönme sayısının, asal periyodu $q$ olan, dönmedeki gibi sıralanmış ve diğer bütün yörüngeleri çeken periyodik yörüngeler anlamına geldiğini ispatlamak;
- dönme sayısı irrasyonel olduğunda Poincaré'nin dönmeye yarı eşlenikliğini kurmak ve gezgin aralıklı Denjoy örneğini anlatmak;
- Denjoy teoremini, yani dönme sayısı irrasyonel olan bir $C^2$ difeomorfizmasının dönmeye eşlenik olduğunu ispatlamak;
- Arnold ailesinin mod kilitlenmesini ve şeytan merdivenini açıklamak ve Arnold dillerini ikiye bölme yöntemiyle hesaplamak;
- bir dönmenin en yakın dönüşlerini açısının sürekli kesriyle ilişkilendirmek.

## Ön koşullar

Bölüm 1'den bir çember dönüşümünün yükseltmesine ve derecesine (@def:orb-lift, @prop:orb-lift-exists, @def:orb-degree), dönmelere ve yoğun yörüngelerine (@thm:orb-irrational-rotation), eşlenikliğe (@def:orb-conjugacy) ve $\omega$-limit kümelerine (@def:orb-omega-limit) ihtiyacınız var. N4'ten Prüfer açısına (@def:strm-pruefer) ve çözümlerin karşılaştırılmasına (@lem:strm-angle-comparison) ihtiyacınız var. N3'ten Cantor kümesine (@thm:cpt-cantor-set), toplam değişime (@def:bv-variation) ve Cantor fonksiyonuna (@prop:bv-cantor-function) ihtiyacınız var. Son kısım T1'deki sürekli kesirleri kullanır.

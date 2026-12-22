---
title: "Minimal yüzeyler"
source: content/G3-curves-and-surfaces/11-minimal-surfaces/index.md
source_hash: "d36fa4fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tel çerçeveyi sabunlu suya daldırıp dışarı çıkarın. Çerçevede kalan zar, alanını küçültecek hiçbir küçük değişiklik kalmayana kadar kendini toplar. Bu bölüm, bu anlamda alan için kritik olan yüzeyleri, yani minimal yüzeyleri inceler. İlk kısım, bunların tam olarak ortalama eğriliği $H = 0$ olan yüzeyler olduğunu gösterir. Düzlemsel olmayan bir çerçeve üzerindeki zar, aynı yüzeyin bir bilgisayar programıyla bulunmuş kesitlerinin yanında @fig:msf-opening içindeki resimde görülüyor.

::: figure fig:msf-opening {fig=g3-msf-opening width=1.0}
Solda: bir karenin sınırı üzerindeki, yükseklikleri $x^2 - y^2$ olan bir tel çerçeve ve bir sabun zarının onun üzerinde oluşturduğu minimal yüzey. Sağda: aynı yüzeyin $y = 0$ ve $x = 0$ doğruları üzerindeki kesitleri renkli olarak gösterilmiştir; bunlar $32 \times 32$ karelik bir ızgarada gevşetmeyle hesaplanmıştır. Siyah renkte $z = x^2 - y^2$ eyerinin $z = x^2$ ve $z = -y^2$ kesitleri gösterilmiştir. Zar eyerden daha düzdür: $y = 0$ üzerinde eyerin altında, $x = 0$ üzerinde eyerin üstünde kalır.
:::

İlk örnekler klasiktir. Katenoit tek minimal dönel yüzeydir, helikoit düzlem dışındaki tek regle minimal yüzeydir ve Scherk ile Enneper on dokuzuncu yüzyılda iki yüzey daha buldu. İzotermal koordinatlarda bir yüzey, ancak ve ancak koordinat fonksiyonları harmonikse minimaldir. Bu, minimal yüzeylerin incelenmesini karmaşık analize dönüştürür. Weierstrass-Enneper formülleri iki $f$ ve $g$ fonksiyonundan bir minimal yüzey kurar ve biz bunları polinomlarla kullanırız. Bu formüller, katenoidin aynı metriğe sahip bir minimal yüzeyler ailesi boyunca helikoide bükülebildiğini ve bir minimal yüzeyin Gauss dönüşümünün konform olduğunu gösterir. Son kısım Douglas ile Radó'nun ve Bernstein'ın teoremlerini söyler ve minimal grafikleri gevşetmeyle hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabilirsiniz:

- alanın birinci varyasyonunu hesaplamak ve bir yüzeyin ancak ve ancak $H = 0$ ise alan için kritik olduğunu göstermek;
- grafikler için minimal yüzey denklemini türetmek ve katenoidin, helikoidin, Scherk yüzeyinin ve Enneper yüzeyinin minimal olduğunu kontrol etmek;
- katenoidin tek minimal dönel yüzey olduğunu ispatlamak ve iki halkadan geçen katenoitleri bulmak;
- izotermal koordinatlarda bir yüzeyin, ancak ve ancak koordinat fonksiyonları harmonikse minimal olduğunu, minimal yüzeylerin izotermal koordinatlara sahip olduğunu ve kompakt minimal yüzey olmadığını ispatlamak;
- Weierstrass ve Enneper formülleriyle Weierstrass verisinden minimal yüzeyler kurmak, metriğini, normalini ve eğriliğini hesaplamak;
- bir minimal yüzeyde $K \le 0$ olduğunu ve $K \ne 0$ olan yerlerde Gauss dönüşümünün konform olduğunu ispatlamak ve toplam eğrilikleri hesaplamak;
- minimal yüzey denklemini bir ızgarada gevşetmeyle çözmek ve yöntemin hatasını tahmin etmek.

## Ön bilgiler

Regüler yüzeylere ve yerel grafiklere (@def:rsf-regular-surface, @prop:rsf-local-graph), stereografik izdüşüme (@eq:rsf-stereo) ve bir harita olarak Enneper yüzeyine (@eq:rsf-enneper) ihtiyacınız var. Bölüm 4'ten birinci temel formu ve alanı (@def:ffm-area), izotermal koordinatları (@def:ffm-isothermal, @thm:ffm-isothermal-existence) ve yerel izometrileri (@thm:ffm-isometry-criterion) bilmeniz gerekir. Bölüm 5'ten Gauss dönüşümünü, ikinci temel formu (@lem:gmap-second-form-coefficients) ve ortalama eğriliği, Bölüm 6'dan bir haritada $H$ ve $K$ için formülleri (@thm:gcv-formulas) bilmeniz gerekir. N2'den [[harmonic-function|harmonik fonksiyonları]] ve onların maksimum ilkesini (@prop:hder-no-interior-max), [[laplacian|Laplace operatörünü]], Poincaré lemmasını (@thm:poincare-lemma) ve Lagrange çarpanlarını bilmeniz gerekir. @sec:msf-weierstrass için karmaşık sayılar ve karmaşık katsayılı polinomlar yeterlidir. Holomorf fonksiyonlar yalnızca açıklamalarda geçer.

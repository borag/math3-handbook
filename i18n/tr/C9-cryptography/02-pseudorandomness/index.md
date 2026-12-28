---
title: Tek yönlü fonksiyonlar ve sözde rastgelelik
source: content/C9-cryptography/02-pseudorandomness/index.md
source_hash: "467e7ccf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

128 rastgele bit, bir milyon rastgele bitin işini görebilir mi? Shannon sınırı, saldırganın süresi sınırsızsa hayır der. Bu bölüm, saldırgan verimli olmak zorundaysa ve bir problem ortalamada zorsa evet der. Problem neredeyse her türden olabilir. Gereken tek şey, hesaplanması kolay, tersinin bulunması zor olan bir fonksiyondur.

::: figure fig:owfn-map {fig=c9-owfn-map width=1.0}
Bu bölümün gerektirmeleri. Bir kutudan başka bir kutuya giden ok, birinci nesnenin ikincisini verdiğini söyler. Boyalı dört kutunun her birinden diğerlerine ulaşılır, bu yüzden bu dört nesnenin ya hepsi vardır ya da hiçbiri yoktur. Kesikli ok ispatsız olarak ifade edilir (@prop:owfn-hill). Tek yönlü permütasyonlar diğerlerinin hepsini verir, ama onlara geri dönen bir yol bilinmiyor.
:::

@fig:owfn-map plandır. Tek yönlü bir permütasyondan önce rastgele görünen bir bit, sonra birçok bit, sonra üstel sayıda değeri olan bir fonksiyon, sonra da bir permütasyon elde ederiz. Her ok, kesin kaybı belirtilmiş bir güvenlik indirgemesidir ve neredeyse hepsi hibrit argümanı (@thm:secd-hybrid) kullanır. Birinci kutunun boş olmadığını hiç kimse ispatlamadı. Bu yüzden buradaki her teorem şu biçimdedir: bu zorsa, şu güvenlidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- doğrusal bir üretecin çıktısını birkaç terimden öngörmek;
- tek yönlü fonksiyonu tanımlamak ve hangi adayların kullanımda olduğunu söylemek;
- gizli bir kelimeyi, bir yazı turadan biraz daha sık haklı çıkan bir kâhinden bulmak;
- tek yönlü bir permütasyondan güvenli bir üreteç kurmak ve onu, kesin kaybıyla birlikte, uzatmak;
- güvenlik ile sonraki bitin öngörülemezliğinin denkliğini kullanmak;
- bir üreteçten sözde rastgele bir fonksiyon, bir fonksiyondan da sözde rastgele bir permütasyon kurmak;
- bir permütasyonun kaç sorgudan sonra bir fonksiyon gibi görünmekten çıktığını hesaplamak.

## Ön koşullar

Bölüm 1'den avantaj (@def:secd-advantage, @def:secd-distinguisher), hibrit argüman (@thm:secd-hybrid), verimli saldırganlar ve ihmal edilebilir fonksiyonlar (@def:secd-efficient, @def:secd-negligible), indirgemeler (@def:secd-reduction) ve fark lemması (@lem:secd-difference) gerekir. P1'den [[pairwise-independent|ikişerli bağımsız]] olaylar, [[variance|varyans]] (@def:variance), Chebyshev eşitsizliği (@thm:chebyshev-inequality) ve doğum günü problemi (@prop:birthday) gerekir. A5'ten [[linear-feedback-shift-register|doğrusal geri beslemeli kaydırma yazmacı]] (@def:ffld-lfsr) gerekir. T1'den $n$ modülünde mertebe (@prop:ord-divides), [[primitive-root|ilkel kökler]] (@thm:ord-primitive-p), Euler ölçütüyle birlikte [[quadratic-residue|karesel kalanlar]] (@thm:qres-euler-criterion) ve $n$ modülünde kareköklerin sayısı (@prop:qres-mod-n-count) gerekir.

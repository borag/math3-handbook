---
title: "Bir olay diğeri hakkında bilgi verdiğinde: koşullu olasılık"
source: content/S21-counting-and-probability/08-given-information/index.md
source_hash: "0fd01d59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ailenin iki çocuğu var. Çocukların erkek mi kız mı olduğunu bilmiyorsunuz ama anne size şunu söylüyor: “En az biri kız.” İki çocuğun da kız olma olasılığı kaçtır? Çoğu kişi $\frac{1}{2}$ cevabını verir, çünkü diğer çocuk ya erkektir ya kız. Doğru cevap $\frac{1}{3}$ olur.

::: figure fig:cnd-opening {fig=s21-cnd-opening width=0.6}
İki çocuklu, eş olasılıklı dört aile. Büyük çocuk başta yazılmıştır. “En az biri kız” haberi EE ailesini eler. Üç aile kalır ve bunlardan yalnızca birinde, KK ailesinde, iki kız vardır.
:::

@fig:cnd-opening nedenini gösteriyor. Büyük çocuk başta yazıldığında EE, EK, KE ve KK aileleri eş olasılıklıdır. Haber yalnızca EE ailesini eler. Eş olasılıklı üç aile kalır ve iki kız bunlardan biridir. Haber örnek uzayı değiştirmiştir, bu yüzden olasılığı da değiştirmiştir. Bu bölümde, bir olayın gerçekleştiğini öğrendikten sonra bir olasılığı nasıl bulacağınızı göreceksiniz.

::: note {for=teachers}
@sec:cnd-restrict kısmı saymadan başlar: $B$ olayının gerçekleştiğini bildiğimizde $B$ yeni örnek uzay olur. @sec:cnd-definition kısmı bunu $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$ tanımına dönüştürür. Bu tanım, sıklık tabloları için ve çıktıları eş olasılıklı olmayan modeller için de geçerlidir. @sec:cnd-product kısmı tanımı bir çarpım olarak yazar ve bir ağaç şemasının dalları üzerindeki sayıları açıklar. @sec:cnd-total kısmı bir ağacın yollarını toplar: bu, toplam olasılık kuralıdır. @sec:cnd-reverse kısmı $P(A \mid B)$ ile $P(B \mid A)$ sayılarının farklı olduğunu gösterir ve Bölüm 10'daki Bayes kuralına hazırlık yapar. Sık yapılan hata, $P(A \mid B)$ ifadesini $P(B \mid A)$ diye okumaktır. Öğrencilerden her koşullu olasılığı “olanlar arasında” sözleriyle söylemelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. yeni örnek uzayda sayarak ya da bir sıklık tablosundan koşullu olasılığı bulmak;
2. $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$ tanımını ve koşullu olasılıkların uyduğu kuralları kullanmak;
3. “$A$ ve $B$” olasılığını çarpma kuralı ve ağaç şemasıyla bulmak, geri koymadan yapılan çekilişlerde de;
4. birkaç yoldan gerçekleşebilen bir olayın olasılığını toplam olasılık kuralıyla bulmak;
5. $P(A \mid B)$ ile $P(B \mid A)$ sayılarını birbirinden ayırmak ve birinden ötekini bulmak.

## Başlamadan önce

Bölüm 7'den [[sample-space-school|örnek uzay]], [[event-school|olaylar]], eş olasılıklı çıktılar için $P(A) = \frac{|A|}{|\Omega|}$ kuralı, [[mutually-exclusive-events|ayrık]] olaylar için [[addition-rule-probability|toplama kuralı]] ve tümleyen kuralı gerekir. S13, Bölüm 9'dan aşamalı bir deneyin [[tree-diagram|ağaç şeması]] ve [[without-replacement|geri koymadan]] yapılan çekilişler gerekir.

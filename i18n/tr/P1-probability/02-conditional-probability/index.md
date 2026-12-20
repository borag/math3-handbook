---
title: Koşullu olasılık ve bağımsızlık
source: content/P1-probability/02-conditional-probability/index.md
source_hash: "42bfc245"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kasabada 1000 kişi bir hastalık için taramadan geçiriliyor. Her yüz kişiden ikisinde bu hastalık var. Test, hastalığı olan kişilerin yüzde 95'inde hastalığı buluyor ve hastalığı olmayan kişilerin yüzde 5'i için yanlış alarm veriyor. Sizin testiniz pozitif çıktı. Hasta olmanızın olasılığı nedir? Pek çok kişi yüzde 95 cevabını verir. Doğru cevap yaklaşık yüzde 28'dir.

@fig:cp-natural-frequencies nedenini gösteriyor. 1000 kişiden 20'sinde hastalık var ve test bunlardan 19'unu buluyor. Sağlıklı 980 kişinin yüzde 5'i, yani 49 kişi, yanlış alarm alıyor. Böylece 68 kişinin testi pozitif çıkıyor ve bunların yalnızca 19'u hasta. Testi pozitif olanlar arasında hasta payı $19/68 \approx 0.28$'dir.

::: figure fig:cp-natural-frequencies {fig=p1-bayes-natural-frequencies width=1}
1000 kişilik bir tarama testi, sayılarla gösterilmiş. Her kare bir kişidir. 20 hasta kişi vurgu renginde gösterilir ve testi pozitif çıkan kişilerin koyu bir çerçevesi vardır. Testi pozitif çıkan 68 kişiden yalnızca 19'u hastadır.
:::

Yüzde 95 sayısı başka bir soruyu yanıtlar: hasta kişilerin kaçının testi pozitif çıkar? İki soru birbirine benzer ama farklı gruplara bölerler. Birincisi, testi pozitif çıkan 68 kişiye böler. İkincisi, 20 hasta kişiye böler. Bir grubun içinde hesapladığımız olasılık bir koşullu olasılıktır ve bu bölüm, onunla nasıl hesap yapılacağını ve iki sorunun nasıl birbirinden ayrı tutulacağını anlatır.

Bölümün ikinci fikri bağımsızlıktır. Bir olayın gerçekleştiğini bilmek, diğerinin olasılığını değiştirmiyorsa iki olay bağımsızdır. Yazı tura atışları örnek durumdur. Bağımsızlıkla sonsuz sayıda atışın modelini kurabilir ve bütün sonsuz dizi hakkında sorular sorabiliriz: hiç tura gelir mi, on turalık bir dizi sonsuz kez gelir mi? Borel ve Cantelli'nin lemmaları bu tür soruları yanıtlar. Bölümün sonunda araçları üç ünlü bilmeceye uygularız ve her bilmecenin yanıtının ancak modelini yazdıktan sonra bulunduğunu görürüz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir koşullu olasılığı tanımından hesaplamak ve bir olaya koşullamanın yeni bir olasılık ölçüsü verdiğini ispatlamak;
- çarpma kuralını, toplam olasılık kuralını ve Bayes kuralını bir ağaçla ya da sayılarla kullanmak;
- iki olayın ya da bir olay ailesinin bağımsız olup olmadığına karar vermek ve ikişerli bağımsız olduğu hâlde karşılıklı bağımsız olmayan olaylar vermek;
- sonsuz sayıda bağımsız denemeyi modellemek ve onlarla hesap yapmak;
- Borel ve Cantelli'nin iki lemmasını ifade edip ispatlamak ve bir dizinin olaylarından sonsuz sayıda tanesinin gerçekleşip gerçekleşmediğine karar vermek için kullanmak;
- üç kapı gibi bir bilmece için dürüst bir model yazmak ve yanıtı modelden bulmak.

## Ön koşullar

Bölüm 1'e ihtiyacınız var: bir $(\Omega, \mathcal{F}, \mathbb{P})$ olasılık uzayı, aksiyomlar, tümleyen ve birleşim kuralları, birleşim sınırı ve olasılığın sürekliliği. D1, Bölüm 15'te koşullu olasılık ve bağımsızlık sonlu bir uzayda ele alındı. Bu bölüm onu varsaymaz ama oradaki örnekler yardımcı olur. N1'den, negatif olmayan terimli serilere ve toplamlarına (N1, Bölüm 4) ve kullandığımız yerde ispatlayacağımız $1 - x \le e^{-x}$ eşitsizliğine ihtiyacınız var.

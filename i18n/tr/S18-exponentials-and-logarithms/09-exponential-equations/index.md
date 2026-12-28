---
title: "Üstel denklemleri çözmek"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/index.md
source_hash: "e83a6427"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bakteri kültüründe öğlen 3 bin hücre var ve sayı her saat ikiye katlanıyor. $x$ saat sonra kültürde $3 \cdot 2^x$ bin hücre olur. Hücre sayısı 50 bine ne zaman ulaşır? $3 \cdot 2^x = 50$ denklemini çözmemiz gerekir. 4 saat sonra 48 bin hücre, 5 saat sonra 96 bin hücre vardır. Cevap 4 ile 5 arasındadır. Peki tam olarak nerede? Bunu bir kalem, bir hesap makinesi ve her adım için bir gerekçeyle nasıl buluruz?

::: figure fig:xeq-opening {fig=s18-xeq-opening width=0.8}
$y = 3 \cdot 2^x$ grafiği ve $y = 50$ doğrusu. Tek bir noktada kesişirler: $x = \log_2 \frac{50}{3} \approx 4.059$. $x = 4$ için nokta doğrunun biraz aşağısındadır; $x = 5$ için değer 96'dır ve resmin dışında, doğrunun yukarısındadır.
:::

Bilinmeyeni bir üste bulunan denkleme üstel denklem denir. Bu bölümde bu tür denklemleri üç yolla çözeceğiz. İki taraf da aynı tabanın kuvveti ise üsleri karşılaştırırız. Değilse logaritma alırız. Denklemin içinde ikinci dereceden bir denklem saklıysa $u = b^x$ yazarız. Sonra, yanlış bir kökün çıkabildiği logaritmalı denklemlere ve yönün değişebildiği eşitsizliklere geçeriz.

::: note {for=teachers}
@sec:xeq-same-base, tek tabanlı denklemleri üsleri karşılaştırarak çözer; bunun için yalnızca $b^x$ fonksiyonunun birebir olması gerekir. @sec:xeq-take-logs, $\frac{c}{a} > 0$ olduğunda $a \cdot b^x = c$ denkleminin tek bir çözümü olduğunu ispatlar ve çözümü bir logaritma olarak verir; bu, cildin en önemli sonucudur, ona zaman ayırın. @sec:xeq-quadratic, $u = b^x$ değişken değiştirmesini yapar ve $u \le 0$ olan kökleri eler. @sec:xeq-log-equations logaritmalı denklemleri çözer ve logaritma özelliklerinin neden yanlış köklere yol açabildiğini gösterir: öğrencilerden önce tanım kümesini yazmalarını ve sonunda her cevabı kontrol etmelerini isteyin. @sec:xeq-inequalities eşitsizlikleri çözer; en sık görülen hata, $\log 0.8$ gibi negatif bir logaritmaya bölüp eşitsizliğin yönünü değiştirmemektir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $4^{x + 1} = 8^x$ gibi bir denklemi, iki tarafı da aynı tabanın kuvveti olarak yazarak çözmek;
2. her $a \cdot b^x = c$ denklemini çözmek, tam cevabı logaritmayla, yaklaşık cevabı ondalık sayıyla vermek, çözüm olmadığı durumu söylemek;
3. $4^x - 6 \cdot 2^x + 8 = 0$ gibi denklemleri $u = 2^x$ değişken değiştirmesiyle çözmek;
4. logaritmalı denklemleri çözmek, tanım kümelerini bulmak ve yanlış kökleri elemek;
5. $0.8^n < 0.01$ gibi eşitsizlikleri çözmek ve taban 0 ile 1 arasında olduğunda eşitsizliğin yönünü çevirmek.

## Başlamadan önce

Bölüm 4'ten [[exp-function|üstel fonksiyonu]] ve şeklini bilmeniz gerekir: birebirdir ve her pozitif değeri bir kez ve yalnız bir kez alır (@thm:expf-shape ve @thm:expf-range). Bölüm 7'den [[logarithm|logaritmayı]] (@def:logd-log), Bölüm 8'den [[laws-of-logarithms|logaritmanın özelliklerini]] ve [[change-of-base|taban değiştirmeyi]] bilmeniz gerekir. S15'ten [[zero-product-property|sıfır çarpım özelliğini]] ve [[quadratic-formula|kök formülünü]] bilmeniz gerekir. S11'den [[equivalent-equations|denk denklemleri]] ve [[linear-inequality|birinci dereceden eşitsizlikler]] için kuralları bilmeniz gerekir.

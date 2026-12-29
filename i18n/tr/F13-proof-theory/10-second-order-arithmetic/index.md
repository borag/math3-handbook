---
title: İkinci mertebeden aritmetiğin alt sistemleri
source: content/F13-proof-theory/10-second-order-arithmetic/index.md
source_hash: "9acaedb6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ekranda 0 ile 1 arasında bir sayı var. 0'dan başlıyor. Arada bir yukarı atlıyor ve hiç azalmıyor. Onu bir program hesaplıyor; programı okuyabilir ve ekranı istediğiniz kadar izleyebilirsiniz. Göstergenin sonunda hangi sayının yakınında duracağını söyleyebilir misiniz?

Böyle bir sayı vardır, der analizin bir teoremi: Üst sınırı olan artan bir dizinin limiti vardır. Ama belki de büyük bir atlama ancak bir milyon yıl sonra gelir. @fig:soar-opening içinde gösterge bir süre yerinde durur, sonra yeniden atlar.

::: figure fig:soar-opening {fig=f13-soar-opening width=0.9}
@sec:soar-opening kısmındaki örneğin toplamları, aşama aşama. Gösterge 2, 3, 5 ve 7. aşamalarda, her seferinde duran bir programın payı kadar atlar. Kesikli çizgi $\frac{45}{64}$ limitidir. 4. aşamada iki atlamanın daha geleceğini hiçbir şey göstermez.
:::

Limitini hiçbir programın bulamadığı bir gösterge kuracağız. Demek ki teorem bize hesaplayamadığımız bir sayı verir. Bu, teoremin bir kusuru değildir. Bize, ispatın hiçbir programın karar veremediği bir sayı kümesi kullandığını söyler ve bunun hangi küme olduğunu sorabiliriz.

Son iki bölümün teorileri yalnızca sayılardan söz ediyordu. Şimdi teoriler sayılardan ve sayı kümelerinden söz ediyor ve bir gerçek sayı böyle bir kümedir. En zayıf teori, yalnızca bir programın verilen kümelerden hesaplayabildiği kümeleri ister. Daha güçlü teoriler daha çok küme ister ve daha çok teorem ispatlar. O zaman yeni türden bir soru sorulabilir. Analizin bir teoremini alın. Bir teorinin bu teoremi ispatlayabilmesi için hangi kümeleri içermesi *zorunludur*? Birçok teorem için cevap kesindir: En zayıf teori üzerinde, teorem ile kümeler hakkındaki aksiyom birbirinden çıkar. Böyle cevapların aranmasına tersine matematik denir, çünkü teoremden geriye, aksiyoma gider.

@sec:soar-opening limiti hesaplanabilir olmayan diziyi kurar. @sec:soar-language dili ve $\mathsf{RCA}_0$ temel teorisini verir, @sec:soar-omega-models de onun standart sayılı modellerini betimler. @sec:soar-aca limitler hakkındaki teoremin gerektirdiği aksiyomla ilgilidir. @sec:soar-wkl kısmında, sıfır ve birlerden oluşan ağaçlar üzerine daha zayıf bir aksiyom vardır ve @sec:soar-low-basis onun daha zayıf olduğunu ispatlar. @sec:soar-conservation yeni kümelerin bize sayılar hakkında ne söylediğini sorar. @sec:soar-five beş sistemin hepsine bakar ve @sec:soar-computing kısmında bir program ilk aşamaları hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- hesaplanabilir ve artan bir kesir dizisinin limitinin hesaplanabilir olmayabileceğini göstermek;
- sayıların ve kümelerin bir teorisinin hangi kümeleri içermesi gerektiğini söylemek ve bir küme ailesinin model olup olmadığını kontrol etmek;
- bir teoremin kümeler üzerine bir aksiyoma denk olduğunu iki yönde de ispatlamak;
- sıfır ve birlerden oluşan bir ağaçta, durma problemini hesaplamayan bir yol bulmak;
- kümeleri olan bir teorinin sayılar hakkında yeni cümle ispatlamadığını göstermek;
- beş sistemi, her birine denk olan bir teoremi, burada neyin ispatlandığını ve neyin yalnızca ifade edildiğini söylemek.

## Ön koşullar

F5'ten durma problemine (@thm:halt-halting), kâhinli programlara ve Turing sıçramasına (@def:ahier-turing-reducible, @def:ahier-jump, @thm:ahier-jump) ihtiyacınız vardır. F2'den tamlık teoremine, aritmetiğin standart olmayan sayılar içeren modellerine ve König lemmasına (@thm:psc-konig) ihtiyacınız vardır. Bölüm 8'den $\mathsf{I}\Sigma_1$'e ve onun neleri ispatladığına (@sec:frag-isigma-one) ihtiyacınız vardır.

@sec:soar-conservation ayrıca Bölüm 4'ten $\mathsf{PA}$'nın ordinalini, @sec:soar-five de @thm:frag-parsons teoremini kullanır. Bölüm 4'ü bilmiyorsanız @cor:soar-aca-ordinal sonucunu atlayabilirsiniz.

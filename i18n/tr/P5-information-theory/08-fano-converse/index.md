---
title: Fano eşitsizliği ve karşıt
source: content/P5-information-theory/08-fano-converse/index.md
source_hash: "1bd4fbb0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Biri, hepsi aynı olasılıklı 1000 sayıdan birini seçiyor. 3 bit bilgi taşıyan bir ipucu isteyebilirsiniz, sonra tahmin ediyorsunuz. İpucu istediğiniz kadar akıllıca olabilir. Ne sıklıkta haklı çıkarsınız?

Sayıda $\log 1000 = 9.97$ bit vardır, dolayısıyla yaklaşık 7 bit karanlıkta kalır. Fano eşitsizliği eksik bitleri hatalara dönüştürür: tahminlerinizin en az $\%59$'u yanlıştır. Sınır, ipucunun nasıl oluşturulduğunu ya da nasıl tahmin ettiğinizi sormaz.

Gürültülü bir kanal için bir kod, @fig:cnvs-block ile gösterildiği gibi, aynı oyunu oynar. Mesaj gizli sayıdır, alınan kelime ipucudur, tahmin eden de çözücüdür. Bölüm 7 ipucunun kaç bit taşıyabileceğini söyler. Böylece, henüz kimsenin bulmadığı kodlar da içinde olmak üzere, her kodun hataları için bir sınır elde ederiz.

::: figure fig:cnvs-block {fig=p5-cnvs-block width=1.0}
Bir kanal için bir kod. Kodlayıcı $m$ mesajını $n$ harflik bir kelimeye dönüştürür, kanal bazı harfleri değiştirir ve çözücü mesajı çıktı kelimesinden tahmin eder.
:::

“Hiçbir kod bunu yapamaz” diyen bir teoreme karşıt denir. Bu bölüm kapasite için böyle iki teorem ispatlar. Birincisi, kapasitenin üstünde hatayı 0'dan uzak tutar, ikincisi hatayı 1'e iter. Alıcıyı izleyen bir göndericinin daha iyisini yapıp yapamayacağını da soruyoruz.

Fano eşitsizliğinin bir kanala ihtiyacı yoktur. Son kısım onu istatistikte kullanır; orada gönderici doğadır, alınan kelime de veridir. Eşitsizlik orada, $n$ gözlemden elde edilen bir kestirimin en iyi durumda ne kadar kesin olabileceğini söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tahminden sonra kalan belirsizliği tahminin yanlış olma olasılığıyla, bu olasılığı da kalan belirsizlikle sınırlamak;
- iki entropinin farkını, iki dağılımın toplam varyasyon uzaklığıyla sınırlamak;
- bir kodu oranıyla, ortalama hatasıyla ve en büyük hatasıyla betimlemek ve verilen bir kodlayıcı için en iyi çözücüyü bulmak;
- oranı kapasitenin üstünde olan bir kodun bloklarda ve bitlerde hata yaptığını ispatlamak;
- geri beslemenin belleksiz bir kanalın kapasitesini neden artırmadığını ve neye yaradığını söylemek;
- kapasitenin üstünde uzun kodların neredeyse her zaman başarısız olduğunu ispatlamak;
- birbirinden zor ayırt edilen dağılımların bir kümesinden, bütün kestiricilerin hatası için bir alt sınır çıkarmak.

## Ön koşullar

Bölüm 1: @thm:entr-bounds, @def:entr-conditional, @thm:entr-chain-rule, @thm:entr-conditioning, @cor:entr-subadditivity, @prop:entr-functions, @thm:entr-concave. Bölüm 2: @def:mutu-divergence, @thm:mutu-nonnegative, @prop:mutu-forms, @thm:mutu-chain-rule, @thm:mutu-jointly-convex, @def:mutu-markov-triple, @thm:mutu-data-processing. Alıştırmalar ayrıca @thm:mutu-pinsker sonucunu kullanır. Bölüm 7: @def:cpty-dmc, @def:cpty-capacity, @thm:cpty-kkt, @prop:cpty-examples, @thm:cpty-symmetric, @cor:cpty-minimax, @thm:cpty-n-letters. P1: @thm:union-bound, @thm:markov-inequality, @thm:chebyshev-inequality, @thm:hoeffding, @thm:jensen, @def:geometric ve @prop:markov-tv-formula ile @lem:coupling-inequality sonuçlarıyla birlikte $d_{TV}$ [[total-variation-distance|toplam varyasyon uzaklığı]]. Son kısım N3'ten bir metrik uzay kullanır.

Bütün alfabeler sonludur ve boş değildir, $\log$'un tabanı 2'dir ve $\ln$ doğal logaritmadır. $h$ fonksiyonu ikili entropidir, $W$, $\mathcal{X}$'ten $\mathcal{Y}$'ye bir kanaldır ve $C$ onun kapasitesidir. Önceki gibi, $W_x$, $x$ girdisinin satırıdır.

Programlar `examples/P5/converse/` içindedir.

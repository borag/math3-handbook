---
title: Tipler, doygunluk ve homojen modeller
source: content/F8-model-theory/07-types-saturation/index.md
source_hash: "3377fbb7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sqrt{2}$ sayısı rasyonel doğrunun neresindedir? Bir rasyonel sayı değildir, ama rasyonel sayılar onun nerede olması gerektiğini bilir. $q^2 < 2$ olan her rasyonel $q$'nun üstünde ve $r^2 > 2$ olan her pozitif rasyonel $r$'nin altındadır. Bu betimlemenin her sonlu parçası en az bir rasyonel sayı için doğrudur ve hiçbir rasyonel sayı betimlemenin tamamını sağlamaz. @fig:mtyp-opening betimlemeyi, boşluğun çevresinde daralan bir aralıklar dizisi olarak gösterir.

::: figure fig:mtyp-opening {fig=f8-mtyp-opening width=0.82}
$\sqrt{2}$ yakınında rasyonel doğru. Her köşeli ayraç, uçları rasyonel olan bir $q < x < r$ koşuludur ve koşulların her sonlu kümesinin rasyonel çözümleri vardır. Koşullar hep birlikte geriye yalnızca $\sqrt{2}$'deki boşluğu bırakır. Resim altı ayraç gösterir, öbürlerini göstermez.
:::

Bu türden bir formül kümesi bir *tiptir*. Bir yapıda bulunabilecek ya da bulunmayabilecek bir elemanı betimler. Gerçek doğru bu boşluğu doldurur; rasyonel sıralamanın bir elemanter genişlemesi de onu doldurur. Gerçek sayılar cismi başka boşlukları açık bırakır; örneğin her tam sayıdan büyük olan bir elemanın yerini.

Bu bölüm bir yapının tiplerini ve verilen bir büyüklükteki bütün boşluklarını dolduran yapıları inceler. Bunlar *doygun* modellerdir. Teorilerinin her küçük modelini içerecek kadar büyüktürler ve her küçük kısmi elemanter dönüşümün bir otomorfizmaya genişlemesine yetecek kadar simetriktirler. Sonraki bölümler böyle bir modelin içinde çalışır.

Kısım 7.1 rasyonel doğrunun ve gerçek sayılar cisminin boşluklarına bakar. Kısım 7.2 tipleri tanımlar ve her tipin bir elemanter genişlemede gerçeklendiğini gösterir. Kısım 7.3 tiplerin kümesini kompakt bir uzay yapar, Kısım 7.4 ise bu uzayı, tipleri formüllerle ayırmak için kullanır. Kısım 7.5 doygun modelleri tanımlar ve kurar. Kısım 7.6 doygun, homojen ve evrensel modelleri karşılaştırır. Kısım 7.7 sonraki bölümlerin kullandığı büyük modeli kurar. Kısım 7.8 hangi cebirsel kapalı cisimlerin ve hangi gerçek sıralamaların doygun olduğuna karar verir. Kısım 7.9 doygunluğu bir niceleyici eleme testine çevirir ve onu tam sayıların sıralamasına uygular.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. yoğun bir sıralamada, cebirsel kapalı bir cisimde ve gerçek sayılar cisminde bir küme üzerindeki bütün tipleri betimlemek;
2. bir tipin bir elemanter genişlemede gerçeklendiğini ispatlamak ve tip uzayıyla çalışmak;
3. tipleri ayırarak, bir formülün verilen türden bir formüle denk olduğunu ispatlamak;
4. kardinaller üzerine bir varsayım altında doygun modeller kurmak ve bunların tek olduğunu ispatlamak;
5. doygun, homojen ve evrensel modeller arasında geçiş yapmak;
6. büyük bir modelin içinde çalışmak ve kapanışları otomorfizmalarla hesaplamak;
7. doygun modeller arasında ileri geri yöntemiyle niceleyici elemeyi ispatlamak.

## Ön koşullar

F2'den kompaktlık teoremine (@thm:lsk-compactness), yoğun sıralamalar için [[quantifier-elimination|niceleyici elemeye]] (@thm:dfn-dlo-qe) ve sayılabilir yoğun sıralamalar üzerine Cantor teoremine (@thm:dfn-cantor) ihtiyacınız var. Kısım 7.3, Stone teoremini (@thm:bool-stone) kullanır. F3'ten ardıl kardinaller (@thm:cof-successor-regular), kardinal kuvvetlerinin kuralları (@prop:crd-power-laws) ve sonlu ötesi özyineleme (@thm:tfr-recursion) gerekir. Bölüm 1'den diyagramlar (@prop:mstr-diagram), [[partial-elementary-map|kısmi elemanter dönüşümler]] ve genişletilmeleri (@thm:mstr-extend-map), [[elementary-chain|elemanter zincirler]] (@thm:mstr-elementary-chain), küçük elemanter alt yapılar (@thm:mstr-downward) ve [[definable-closure|tanımlanabilir kapanış]] (@def:mstr-closure) gerekir. Kısım 7.8, Bölüm 5'i (@thm:acfm-elimination) ve Bölüm 6'yı (@thm:rcfm-tarski, @cor:rcfm-line) kullanır. Kısım 7.4 ve 7.9, Bölüm 4'ü (@thm:qelm-separation, @ex:qelm-empty) kullanır.

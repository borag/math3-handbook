---
title: Notlar
source: content/S21-counting-and-probability/09-independent-events/notes.md
source_hash: "5117b611"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

1654 yazında Blaise Pascal ile Pierre de Fermat, şans oyunları hakkında birbirlerine beş mektup yazdı [@oconnor1996p]. Problemlerden biri, çift altı beklemek için bir çift zarın kaç kez atılması gerektiğini bulmaktı. Pascal, Fermat'ya yazdığı Temmuz 1654 tarihli mektupta de Méré'nin hikâyesini anlattı [@fermat1679, p. 181]. De Méré, bir zarla 4 atışta bir altı gelmesinin 671'e 625 oranında bir üstünlük olduğunu biliyordu. İki zarla 24 atışta çift altı gelmesinin ise bir dezavantaj olduğunu da biliyordu, oysa 24'ün 36'ya oranı 4'ün 6'ya oranı gibidir. Pascal'ın sözleriyle bu, onun büyük skandalıydı: önermelerin sabit olmadığını ve aritmetiğin kendisiyle çeliştiğini söylemesine yol açtı [@fermat1679, p. 181]. 671 ve 625 sayıları, 1296 paydası üzerinden $1 - \left(\frac{5}{6}\right)^4$ ve $\left(\frac{5}{6}\right)^4$ değerlerinin paylarıdır.

Abraham de Moivre, Doctrine of Chances adlı kitabının Giriş bölümünde tanımları sözcüklerle verdi [@demoivre1738]. Ona göre iki olay, “birbirleriyle hiçbir bağlantıları olmadığında” bağımsızdır. Bu durumda “birinin gerçekleşmesi ötekinin gerçekleşmesini ne ilerletir ne de engeller”. Bağımlı olaylar ise “birinin gerçekleşmesiyle diğerinin gerçekleşme olasılığının değiştiği” olaylardır. Sonra, @sec:idp-repeat kısmındaki gibi, bağımsız olayların olasılıklarını çarptı.

Andrey Kolmogorov, olasılığı aksiyomlara oturtan 1933 tarihli kitabında tanımı çarpma kuralıyla verdi; önce iki olay için, sonra herhangi sonlu sayıda olay için [@kolmogorov1933]. Bunlar @def:idp-independent ve @def:idp-mutual tanımlarıdır.

## Buradan nereye

Bölüm 10, haberi tersine çevirmek için koşullu olasılığı kullanır. Oradaki tıbbi testte bir test sonucunun hastalığa bağlı olduğu varsayılır, yani iki olay bilerek bağımlı seçilmiştir. Bölüm 12, @ex:idp-three-shots örneğindeki gibi, $n$ bağımsız denemenin ağaç şemasının yollarını sayar ve binom dağılımını bulur. P1'de @def:idp-mutual tanımı, herhangi bir olasılık uzayında bağımsızlığın temelidir. Aynı çarpma kuralı bağımsız rastgele değişkenleri tanımlar ve bağımsız denemeler çarpım uzayları olur.

## Başka kitaplar

Grinstead ve Snell, bağımsız olayları koşullu olasılık bölümlerinde çok sayıda alıştırmayla ele alır [@grinstead1997]. Blitzstein ve Hwang, olayların bağımsızlığını Bölüm 2'de verir ve ikişerli bağımsızlığın yeterli olmadığı uyarısını yapar [@blitzstein2019]. Feller, koşullu olasılığı ve bağımsızlığı Bölüm V'te, ardından tekrarlanan bağımsız denemeleri ele alır [@feller1968].

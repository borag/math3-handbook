---
title: "Turing makineleri"
source: content/F5-computability/02-turing-machines/index.md
source_hash: "5d42e3b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 bir algoritmayı yazmaç programı olarak tanımladı ve bu tanımda, her algoritmanın yakalandığını gösteren hiçbir şey yoktur. $\mathrm{inc}$ ve $\mathrm{dec}$ komutlu bir makine, kâğıt ve kalemle çalışan bir insanın yapabildiği her şeyi neden yapabilsin? 1936'da Turing bu türden bir soruyu öbür uçtan yanıtladı. Hesap yapan bir insana baktı, işi en küçük adımlarına indirdi ve aynı adımları atan bir makine buldu. @fig:turm-opening, makinesinin ikili düzende $1011$ sayısına $1$ eklemesini, her satırda bir adım olacak biçimde gösteriyor.

::: figure fig:turm-opening {fig=f5-turm-opening width=1.0}
@prop:turm-binary-successor içindeki Succ makinesinin, ikili düzende on bir olan $1011$ girdisi üzerindeki çalışması. Her satır bir adım daha atıldıktan sonraki şerittir ve zaman sayfada aşağı doğru akar. Çerçeveli hücre kafanın altındadır, durum ise sağdadır. Makine girdinin sonuna kadar sağa yürür, sağdan başlayarak elde ile $1$ ekler ve geri yürür. $10$ adımdan sonra şeritte on iki olan $1100$ bulunur.
:::

Bu bölüm Turing makinesini ve çalışmalarını tanımlar ve makinenin, Bölüm 1'deki yazmaç makinesiyle aynı kısmi fonksiyonları hesapladığını gösterir. İlk kısım, Turing'in, makinesinin bir insanın kurala göre yapabildiği her şeyi yapabildiğine dair akıl yürütmesini okur. Sonraki iki kısım makineyi, konfigürasyonlarını ve hesapladığı fonksiyonları tanımlar. Ardıl, kopyalama ve palindromlar için makineler çalıştırır ve bir çalışmanın resmi olarak uzay-zaman diyagramını kullanır. Dördüncü kısım şeritler, kafalar ve simgeler ekler ve hiçbirinin güç katmadığını, bunun bedelinin de adım sayısının en çok karesine çıkması olduğunu gösterir. Beşinci kısım yazmaç programlarını Turing makinelerine, Turing makinelerini de yazmaç programlarına derler. D2'ye bir bağlantı olan altıncı kısım, sonlu bir otomatın kafası yalnızca sağa giden bir Turing makinesi olduğunu gösterir. Son kısım bütün küçük makineleri boş bir şerit üzerinde çalıştırır ve hiçbir makinenin yetişemeyeceği kadar hızlı büyüyen bir fonksiyon olan meşgul kunduzla tanışır. `examples/F5/tm` Go paketi, bölümün her makinesini çalıştırır, konfigürasyonlarını ve uzay-zaman diyagramlarını yazdırır ve adımlarını sayar. Böylece metindeki her sayıyı kendiniz kontrol edebilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Turing'in hesap yapan bir insanı çözümlemesinin adımlarını belirtmek ve her adımın makinenin tanımına ne kattığını söylemek;
- bir Turing makinesini elle çalıştırmak, konfigürasyonlarını $u\,q\,v$ biçiminde yazmak ve uzay-zaman diyagramını çizmek;
- ikili düzende ardıl için, bir dizgiyi kopyalamak için ve palindromlar için Turing makineleri yazmak ve adımlarını saymak;
- birkaç şeritli bir makineyi tek şeritli bir makineyle adım sayısı sınırıyla birlikte simüle etmek ve tek yönlü bir şeridin ve iki simgenin neden yettiğini açıklamak;
- bir yazmaç programını bir Turing makinesine, bir Turing makinesini bir yazmaç programına derlemek ve iki modelin aynı kısmi fonksiyonları hesapladığını ispatlamak;
- sonlu bir otomatı yalnızca sağa giden bir Turing makinesi olarak görmek ve palindromların karar verilebilir olduğunu ama düzenli olmadığını ispatlamak;
- $\Sigma(n)$ ve $S(n)$ meşgul kunduz fonksiyonlarını tanımlamak ve $n \le 3$ için bunları bütün makineler üzerinde bir aramayla sınırlamak.

## Ön koşullar

Bölüm 1'den yazmaç makinelerine ve programlarına (@def:rgm-program), konfigürasyonlara ve çalışmalara (@def:rgm-configuration), kısmi fonksiyonlara ve hesaplanabilir fonksiyonlara (@def:rgm-partial-function, @def:rgm-computable), @sec:rgm-macros kısmındaki makrolara ve karar verilebilir kümelere (@def:rgm-decidable) ihtiyacınız var. F1'den fonksiyonlara, tümevarıma ve güvercin yuvası ilkesine ihtiyacınız var. Bir alfabe üzerindeki kelimeler ve uzunlukları F2'deki gibi kullanılır. D12'nin Turing makinesi (@def:npc-turing-machine) ve D2'nin sonlu otomatı (@def:tfm-automaton) bu bölümün makinelerinin yanında görünür ve bölüm, bunlardan kullandıklarını hatırlatır.

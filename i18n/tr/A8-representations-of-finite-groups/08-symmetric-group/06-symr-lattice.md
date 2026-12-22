---
title: "Young kafesi"
source: content/A8-representations-of-finite-groups/08-symmetric-group/06-symr-lattice.md
source_hash: "7453ea6a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadarki tabloların derecelerinde, diyagramların açıkladığı bir örüntü vardır. $n = 0$ için $\emptyset$ boş bölüntüsüyle birlikte, bütün $n \ge 0$'ların bütün bölüntülerini bir araya koyun. Onları diyagramlarının içerilmesine göre sıralayın. $n$'nin bir $\lambda$ bölüntüsü, $n - 1$'in bir $\mu$ bölüntüsünü, $\lambda$'nın diyagramı $\mu$'nün diyagramına bir kutu eklenerek elde ediliyorsa örter. Bu sıralı küme Young kafesidir ve @fig:symr-young-lattice onu $n = 5$'e kadar gösterir.

::: figure fig:symr-young-lattice {fig=a8-symr-young-lattice width=0.95}
Boş diyagramdan $5$'in yedi bölüntüsüne kadar Young kafesi; her $n$ için bir düzey vardır. Bir ayrıt, aralarındaki fark tek bir kutu olan iki diyagramı birleştirir. Her diyagramın yanındaki sayı $f^\lambda$'dır, yani boş diyagramdan ona çıkan yolların sayısıdır. Bu sayı, diyagramın bir düzey altında örttüğü diyagramların sayılarının toplamıdır.
:::

$f^\lambda$, her diyagramın bir öncekini örttüğü $\emptyset = \lambda^{(0)}, \lambda^{(1)}, \dots, \lambda^{(n)} = \lambda$ yollarının sayısı olsun. Bir yolun son adımı, $\lambda$'da hem satırının hem sütununun sonunda bulunan bir kutu ekler. Demek ki $f^\emptyset = 1$ ve
$$ f^\lambda = \sum_{\mu} f^\mu , $$
olur; toplam $\lambda$'nın örttüğü $\mu$'ler üzerinden alınır. Bir yol, $\lambda$'nın $1, \dots, n$ ile, satırları soldan sağa ve sütunları yukarıdan aşağıya artan bir doldurmasıyla aynı şeydir. Doldurmayı elde etmek için $k$ adımında eklenen kutuya $k$ yazın. Bir yolun her diyagramını köşegene göre yansıtmak $\lambda'$'ya giden bir yol verir, dolayısıyla $f^{\lambda'} = f^\lambda$ olur.

İndirgeme bağıntısı $n = 4$ için $(4), (3, 1), (2, 2), (2, 1, 1), (1^4)$'e $f^\lambda = 1, 3, 2, 3, 1$ sayılarını verir. $n = 5$ için $(5), (4, 1), \dots, (1^5)$'e $1, 4, 5, 6, 5, 4, 1$ verir. Bunlar $S_4$ ve $S_5$ tablolarının dereceleridir. $n = 6$ için @alg:symr-gram-schmidt algoritmasının bulduğu dereceler yine $f^\lambda$'lardır, örneğin $\chi^{(3, 2, 1)}(1) = f^{(3, 2, 1)} = 16$'dır. Bölüm 9 bütün $\lambda$'lar için $\chi^\lambda(1) = f^\lambda$ olduğunu ispatlar ve $\chi^\lambda$ için bir modülün, $\lambda$'ya giden yollarla indislenen bir tabanını kurar.

Örneğin $\emptyset, (1), (2), (2, 1), (3, 1), (3, 2)$ yolu kutularını sırayla birinci satıra, birinci satıra, ikinci satıra, birinci satıra ve ikinci satıra ekler. Satırları $1, 2, 4$ ve $3, 5$ olan doldurmayı verir. Bu doldurmanın her satırı ve her sütunu artar ve $(3, 2)$'nin böyle her doldurması tek bir yoldan gelir.

Kafesin ayrıtları tablolarda da görünür. $S_4$'ün karakterlerini, $4$'ü sabit bırakan permütasyonların $S_3$ alt grubuna kısıtlayın. $S_3$'ün $1$, $(1\ 2)$ ve $(1\ 2\ 3)$ sınıfları, $S_4$'ün aynı adlı sınıflarının içindedir. Demek ki $\chi^{(3, 1)} = 3, 1, -1, 0, -1$'in kısıtlaması $3, 1, 0$'dır; bu da $\chi^{(3)} + \chi^{(2, 1)}$'dir. Aynı şekilde $\chi^{(2, 2)}$'nin kısıtlaması $\chi^{(2, 1)}$, $\chi^{(2, 1, 1)}$'in kısıtlaması $\chi^{(2, 1)} + \chi^{(1^3)}$'tür. Her durumda bileşenler, $\lambda$'nın örttüğü bölüntülerdir ve her biri bir kez geçer. Bölüm 9 bu kuralı bütün $n$'ler için Kısım 9.5'te ispatlar; o zaman $f^\lambda$'nın indirgeme bağıntısı, $n$ üzerinde tümevarımla $\chi^\lambda(1) = f^\lambda$ verir.

Kafesin $n$ düzeyi üzerinden iki toplam, sonraki sonuçları önceden haber verir. Birincisi şudur:
$$ \sum_\lambda (f^\lambda)^2 = n! . $$
$n = 5$ için bu, $1 + 16 + 25 + 36 + 25 + 16 + 1 = 120$'dir. $\chi^\lambda(1) = f^\lambda$ olduğu bilinince bu, @cor:chor-sum-squares sonucudur; Bölüm 9 bunu Kısım 9.5'te kafesten de ispatlar. İkincisi, $\sum_\lambda f^\lambda$ toplamları $n = 1, \dots, 5$ için $1, 2, 4, 10, 26$'dır. Bunlar $\sigma^2 = 1$ olan $\sigma \in S_n$ permütasyonlarının sayılarıdır. $n = 4$ için birim eleman, $6$ transpozisyon ve iki ayrık transpozisyonun $3$ çarpımı vardır, toplam $10$. Bölüm 10 bunu Kısım 10.4'te, $S_n$'nin her indirgenemez temsilinin rasyonel matrislerle yazılabildiği yolundaki Bölüm 9 olgusuyla ispatlar.

::: check chk:symr-lattice
1. $f^{(3, 2, 1)}$'i indirgeme bağıntısından ve $n = 5$ için olan sayılardan hesaplayın.
2. $(3, 2)$'nin, satırları ve sütunları artan beş doldurmasını listeleyin.
3. $n = 5$ için $\sum_\lambda f^\lambda = 26$ olduğunu, $\{1, \dots, 5\}$'in karesi $1$ olan permütasyonlarını sayarak kontrol edin.
:::

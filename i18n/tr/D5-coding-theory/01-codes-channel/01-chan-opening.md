---
title: "Gürültülü bir hattan dört bit"
source: content/D5-coding-theory/01-codes-channel/01-chan-opening.md
source_hash: "7c806b85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayarın gönderdiği ileti, bir alfabe üzerinde bir [[word|kelimedir]] (@def:word): her biri sonlu bir $A$ kümesinden alınmış sembollerin bir listesi. Çoğu zaman $A$ kümesi $\{0, 1\}$'dir ve kelimeler bit dizgileridir. Bir hat, bir radyo bağlantısı ya da bir disk, bir biti çevrilmiş olarak ya da alıcının okuyamayacağı kadar silik olarak verebilir. Kodlama teorisi, kelimeye gönderilmeden önce planlı bir fazlalık ekler; böylece alıcı hasarı bulup giderebilir.

Gönderdiğimiz şeyin en çok bir bitini çeviren bir hat üzerinden $d_1 d_2 d_3 d_4$ gibi 4 bit göndermek istiyoruz. Alıcının veriyi her zaman geri elde etmesi için hangi kelimeleri göndermeliyiz ve bu kelimeler ne kadar kısa olabilir?

## Her biti üç kez göndermek

İlk plan her biti üç kez gönderir, böylece 4 bit 12 bit olur. Alıcı her üçlü grupta çoğunluk oyuna bakar. Bir çevirme bir gruptaki bir oyu değiştirir ve o grupta yine iki doğru oy kalır. $000$ ve $111$ kelimeleri, uzunluğu 3 olan tekrar kodunu oluşturur. Bu kod 1 veri bitini 3 bitte gönderir, bu yüzden oranı $1/3$'tür.

Çoğunluk oyu, alınan grubu, örneğin $010$'ı, izin verilen $000$ ve $111$ kelimeleriyle karşılaştırır. Bu grup $000$'dan bir yerde, $111$'den iki yerde farklıdır, bu yüzden alıcı en yakın izin verilen kelime olan $000$'ı seçer. Bu bölümün bütün çözücüleri bu biçimde çalışır.

## A1'in Hamming kodu

A1, Kısım 4.7'de daha iyi bir plan kurdu. Bu plan 4 veri bitini 7 bitlik bir kelimenin 3, 5, 6 ve 7. yerlerine koyar, 1, 2 ve 4. yerleri denetim bitleriyle doldurur (@alg:hamming). Gönderebildiği 16 kelime, @eq:hamming-matrix ile verilen $3 \times 7$ boyutlu $H$ matrisinin sıfır uzayıdır; $H$'nin $j$. sütunu $j$ sayısının ikilik tabanda yazılışıdır. Hat $j$. biti çevirdiğinde, alınan $r$ kelimesi için $H r$, $j$. sütuna, yani $j$ sayısına eşittir; böylece alıcı hangi biti geri çevireceğini bilir. @ex:hamming-run örneğinde 1011 verisi 0110011 kelimesi olur, hat 5. biti çevirir, alıcı da $H r$'den 5'i okur ve 5. biti geri çevirir (@fig:chan-opening).

Bu kod 4 veri bitini 7 bitte gönderir, bu yüzden oranı $4/7$'dir ve bu $1/3$'ten çok daha iyidir. 16 kelimesi, 0000, 0001, ..., 1111 veri kelimelerinin sırasıyla şunlardır:
$$ \begin{array}{cccccccc} 0000000 & 1101001 & 0101010 & 1000011 & 1001100 & 0100101 & 1100110 & 0001111 \\ 1110000 & 0011001 & 1011010 & 0110011 & 0111100 & 1010101 & 0010110 & 1111111 \end{array} $$
$0000000$ ve $1111111$ dışında, bunların yedisinde üç tane 1, yedisinde dört tane 1 vardır. Herhangi ikisi en az üç yerde farklıdır. A1 bu olguyu alıştırma olarak bıraktı; @sec:chan-codes, bir hatayı düzeltmek için gereken şeyin tam olarak bu olduğunu gösterir.

## Bunu 6 bit yapabilir mi?

Uzunluğu 6 olan 16 kelimenin bu işi gördüğünü varsayalım. İki $u$ ve $v$ kelimesi yalnız bir yerde farklıysa, $u$'yu alan alıcı $u$'nun mu gönderildiğini, yoksa $v$'nin gönderilip bir bitin çevrildiğini mi ayırt edemez. İki yerde farklılarsa, bu yerlerin birini $u$'da, ötekini $v$'de çevirin: ikisi de aynı kelimeyi verir ve alıcı yine karar veremez. Demek ki 16 kelimenin herhangi ikisi en az üç yerde farklı olmalıdır.

`examples/D5/channel` paketinin `MaxCode` fonksiyonu, uzunluğu $n$ olan ikili kelimelerden, herhangi ikisi en az $d$ yerde farklı olan en büyük kümeyi arar. $00 \cdots 0$'ın kümede olduğunu varsayabilir, çünkü her kelimede aynı yerleri çevirmek iki kelimenin nerede farklı olduğunu değiştirmez. Öteki kelimeleri artan sırayla dener ve kalan kelimeler o ana kadarki en iyi kümeyi geçemeyecekse o dalı bırakır. $n = 6$ ve $d = 3$ için 8 kelime bulur, örneğin 000000, 010101, 100110, 110011, 111000, 101101, 011110 ve 001011. Bunlar Hamming kodunun 0 ile biten kelimeleridir, son bitleri çıkarılmış olarak. 9 kelimelik bir küme yoktur, dolayısıyla 16 kelimelik bir küme de yoktur. Aynı arama $n = 3, 4, 5, 6, 7$ için sırasıyla 2, 2, 4, 8 ve 16 kelime verir. Demek ki 4 biti bir çevirmeye karşın taşıyan en küçük uzunluk 7 bittir ve Hamming kodu bu uzunluğa ulaşır.

Arama süresi $n$ ile hızla büyür ve $n = 30$ için hiçbir bilgisayar aramayı bitiremez. @sec:chan-codes aramanın yerine bir sayım koyar: 16 kelimenin her biri, en çok bir çevirme uzaklığındaki 7 kelimeden oluşan kendi kümesine ihtiyaç duyar ve $16 \cdot 7 = 112$, uzunluğu 6 olan kelimelerin sayısı $2^6 = 64$'ten büyüktür. Bu, bu kitabın her bölümünün planının ilk örneğidir. Bir program küçük bir durumu aramayla çözer, bir teorem bütün durumları çözer ve ikisini karşılaştırırız.

## Başka alfabeler üzerinde kelimeler

Bir kod DNA'nın dört harfini, yani $A, C, G, T$ harflerini, bir baytın 256 değerini ya da sonlu bir $\mathbb{F}_q$ cisminin $q$ elemanını da kullanabilir. $q$ harfli bir $A$ alfabesi üzerinde uzunluğu $n$ olan kelimeler, $q^n$ elemanlı $A^n$ kümesini oluşturur. Bölüm 2-13'te alfabe sonlu bir cisimdir, böylece kelimeleri toplayabilir ve skalerlerle çarpabiliriz. Bu bölümde sonuçların çoğu her alfabe üzerinde geçerlidir ve bir cisme ihtiyaç duyduğumuzda bunu söyleriz.

::: check chk:chan-opening
1. Uzunluğu 3 olan tekrar kodunun alıcısı $110\,000\,101\,111$ bitlerini, yani 12 bit alıyor. Hangi 4 veri bitini döndürür?
2. Hamming kodunun tam olarak üç yerde farklı iki kelimesini ve tam olarak dört yerde farklı iki kelimesini bulun.
3. `MaxCode` araması neden $000000$'ın kelimelerden biri olduğunu varsayabilir?
:::

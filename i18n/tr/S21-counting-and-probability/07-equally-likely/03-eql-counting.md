---
title: "Çıktıları saymak"
source: content/S21-counting-and-probability/07-equally-likely/03-eql-counting.md
source_hash: "39e7db8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eş olasılıklı çıktılarda her olasılık bir $\frac{|A|}{|\Omega|}$ kesridir. Bu yüzden her problem iki sayma problemine dönüşür: örnek uzayı sayın ve olayı sayın. Bölüm 1-3'teki araçlar ikisini de yapar. Temel kural, kesrin payını ve paydasını aynı biçimde saymaktır. Örnek uzay sıralı listeleri sayıyorsa olay da sıralı listeleri saymalıdır.

## İskambil elleri

52 karttan 5 kartlık bir el bir seçimdir: kartların geliş sırası eli değiştirmez. Bu yüzden örnek uzay, destenin 5 elemanlı bütün alt kümelerinin kümesidir ve
$$ |\Omega| = \binom{52}{5} = 2\,598\,960. $$
Kartlar iyi karıldığında her el eş olasılıklıdır.

::: example ex:eql-two-aces (Tam iki as)
Tam iki as içeren bir el oluşturmak için 4 asın 2'sini, sonra as olmayan 48 kartın 3'ünü seçin. Çarpma yoluyla sayma ilkesine göre
$$ \binom{4}{2}\binom{48}{3} = 6 \cdot 17\,296 = 103\,776 $$
böyle el vardır. Bu yüzden $P(\text{tam iki as}) = \frac{103\,776}{2\,598\,960} \approx 0.040$ olur. Yaklaşık 25 elden birinde tam iki as vardır.
:::

::: example ex:eql-flush (Renk)
Renk, 5 kartın hepsinin aynı takımdan olduğu bir eldir. Takımı 4 yolla, sonra onun 13 kartından 5'ini $\binom{13}{5} = 1287$ yolla seçin. Böylece $4 \cdot 1287 = 5148$ renk vardır ve olasılık $\frac{5148}{2\,598\,960} \approx 0.002$ olur, yani yaklaşık 500 elde bir.
:::

::: example ex:eql-at-least-ace (En az bir as)
“En az bir as” olayının tümleyeni “hiç as yok”tur, yani as olmayan 48 karttan 5 kartlık bir el. Bu yüzden şunu buluruz:
$$ P(\text{en az bir as}) = 1 - \frac{\binom{48}{5}}{\binom{52}{5}} = 1 - \frac{1\,712\,304}{2\,598\,960} \approx 0.341. $$
:::

::: pitfall pit:eql-ace-twice (Önce bir as seçin, sonra herhangi dört kart)
Leo, en az bir as içeren elleri “bir ası 4 yolla seçin, sonra diğer 51 karttan 4 kartı daha $\binom{51}{4}$ yolla seçin” diye sayıyor. Bu $4 \cdot 249\,900 = 999\,600$ el ve yaklaşık 0.385 olasılık verir, ki bu doğru değerden büyüktür. Maça asıyla kupa asını içeren bir el iki kez sayılır: bir kez önce maça seçilerek, bir kez de önce kupa seçilerek. Daha çok as içeren bir el daha da çok kez sayılır. @ex:eql-at-least-ace içindeki tümleyen bu sorundan kaçınır.
:::

## Kurullar ve çekilişler

::: example ex:eql-committee (Kurayla kurul)
Bir sınıfta 12 kız ve 8 erkek öğrenci var. Kurayla 4 kişilik bir kurul seçiliyor, yani 4 öğrencilik her küme eş olasılıklıdır. 2 kız ve 2 erkek olma olasılığı kaçtır?

$\binom{20}{4} = 4845$ kurul vardır. 2 kız ve 2 erkekli kurulların sayısı $\binom{12}{2}\binom{8}{2} = 66 \cdot 28 = 1848$'dir. Böylece olasılık $\frac{1848}{4845} \approx 0.381$'dir.
:::

::: example ex:eql-lottery (49 sayıdan 6 sayı seçilen loto)
Bir lotoda bilet, 1'den 49'a kadar sayılardan oluşan 6 sayılık bir kümedir ve çekiliş de 6 sayılık bir kümedir. $\binom{49}{6} = 13\,983\,816$ olası çekiliş vardır, bu yüzden bir bilet büyük ikramiyeyi $\frac{1}{13\,983\,816}$ olasılıkla, yani yaklaşık 14 milyonda bir kazanır. Tam 3 sayıyı tutturmak için çekilişte 6 sayınızdan 3'ü ve diğer 43 sayıdan 3'ü bulunmalıdır. Olasılık şudur:
$$ \frac{\binom{6}{3}\binom{43}{3}}{\binom{49}{6}} = \frac{20 \cdot 12\,341}{13\,983\,816} \approx 0.018. $$
:::

## Sıralı çıktılar

Bazı deneylerde sıra çıktının bir parçasıdır. O zaman örnek uzay listeleri sayar ve permütasyonları ve kuvvetleri kullanırız.

::: example ex:eql-seats (Sırada iki arkadaş)
Aralarında Ayşe ve Eren'in de bulunduğu altı kişi, 6 koltuklu bir sıraya rastgele bir düzende oturuyor. Ayşe ile Eren'in yan yana oturma olasılığı kaçtır?

Örnek uzay, $6! = 720$ sıralamanın kümesidir. Ayşe ile Eren'i tek bir blokta birleştirin. Blok ve diğer 4 kişi, bir sırada 5 şey eder ve bunlar $5! = 120$ sıralamada dizilir, bloğun kendi içinde de 2 sıralama vardır. Böylece $|A| = 2 \cdot 120 = 240$ ve $P(A) = \frac{240}{720} = \frac{1}{3}$ olur.

Daha kısa bir sayım aynı cevabı verir. Yalnızca Ayşe ile Eren'in iki koltuğu önemlidir. Eş olasılıklı $\binom{6}{2} = 15$ koltuk çifti vardır ve bunların 5'i yan yanadır. Böylece olasılık $\frac{5}{15} = \frac{1}{3}$ olur.
:::

@ex:eql-seats içindeki iki sayım farklı örnek uzaylar kullanır: biri 720, biri 15 çıktılıdır. İkisi de doğrudur, çünkü her birinde çıktılar eş olasılıklıdır. Soruyu yine de cevaplayan en küçük örnek uzayı seçin.

## Doğum günü problemi

Artık açılıştaki soruyu cevaplayabiliriz. Her kişinin 365 günden birinde doğduğunu, her günün eş olasılıklı olduğunu ve farklı kişilerin doğum günlerinin birbirine bağlı olmadığını varsayalım. 29 Şubat'ı dışarıda bırakıyoruz.

::: theorem thm:eql-birthday (Ortak doğum günleri)
$n \le 365$ olmak üzere, $n$ kişilik bir grupta en az iki kişinin doğum gününün aynı olma olasılığı şudur:
$$ p_n = 1 - \frac{365 \cdot 364 \cdots (365 - n + 1)}{365^n}. $$
:::

::: proof
Bir çıktı, kişilerin sırasıyla $n$ doğum gününün listesidir. Her doğum gününün 365 seçeneği vardır, bu yüzden $|\Omega| = 365^n$ olur. Olayın tümleyeni “$n$ doğum gününün hepsi farklı” olayıdır. Böyle bir liste için birinci kişinin 365, ikinci kişinin 364 seçeneği vardır ve böyle devam eder; $n$ numaralı kişinin $365 - n + 1$ seçeneği vardır. Çarpma yoluyla sayma ilkesine göre tümleyenin $365 \cdot 364 \cdots (365 - n + 1)$ çıktısı vardır. Tümleyen kuralı $p_n$'yi verir.
:::

$n = 23$ için kesir yaklaşık 0.493'tür, bu yüzden $p_{23} \approx 0.507$ olur. $n = 30$ için $p_{30} \approx 0.706$ olur. @fig:eql-opening içindeki değerler bunlardır.

Olasılık neden bu kadar büyük? 23 kişilik bir grupta $\binom{23}{2} = 253$ kişi çifti vardır ve her çift bir doğum gününü paylaşabilir. “Birisi benimle aynı doğum gününü paylaşıyor mu?” sorusu farklı bir sorudur. Yalnızca 22 çifte bakar, yani beni içeren çiftlere, ve 23 kişilik bir grupta olasılığı $1 - \left(\frac{364}{365}\right)^{22} \approx 0.06$'dır.

::: check chk:eql-counting
1. 5 kartlık bir elin 5 kupadan oluşma olasılığını bulun.
2. Alfabemizin 29 harfinden üç harf rastgele seçiliyor, hiçbir harf iki kez kullanılmıyor ve harfler bir sıraya yazılıyor. Sıranın KAR kelimesi olma olasılığını bulun.
3. Bir kutuda 5 sağlam ve 3 bozuk ampul var. Rastgele iki ampul alınıyor. İkisinin de sağlam olma olasılığını bulun.
4. 4 kişinin doğum günlerinin birbirinden farklı olma olasılığını bulun.
:::

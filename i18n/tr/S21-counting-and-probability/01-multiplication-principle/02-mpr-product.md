---
title: "Çarpma yoluyla sayma ilkesi"
source: content/S21-counting-and-probability/01-multiplication-principle/02-mpr-product.md
source_hash: "2dd1bace"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:mpr-outfits örneğindeki tabloda her biri 3 kıyafetten oluşan 4 satır vardı ve $4 \cdot 3 = 12$ idi. Kafedeki ağaçta 2 dal vardı, her dalın ardından 3 dal, onların her birinin ardından da 2 dal geliyordu ve $2 \cdot 3 \cdot 2 = 12$ idi. Her seferinde sayı bir çarpımdır. Bu kısımda, önceki seçimler ne olursa olsun her seçimin seçenek sayısı aynı olduğunda bunun her zaman böyle olduğunu ispatlayacağız.

## İki seçim

@fig:mpr-grid, iki seçim için nedeni gösteriyor. Çıktıları noktalardan oluşan bir dikdörtgene yerleştirin. İlk seçim satırı, ikinci seçim satırdaki yeri belirler.

::: figure fig:mpr-grid {fig=s21-mpr-grid width=0.8}
@ex:mpr-outfits örneğindeki 12 kıyafet, noktalardan oluşan bir dikdörtgen olarak gösterilmiştir. Her satır bir gömlektir ve her satırda her pantolon için bir nokta vardır. 3 noktalık 4 satır vardır.
:::

::: theorem thm:mpr-product (Çarpma yoluyla sayma ilkesi)
Bir iş iki adımda yapılıyor. İlk adım $m$ yolla yapılabilir. İlk adımın yapılış biçiminin her biri için ikinci adım $n$ yolla yapılabilir. O hâlde işin tamamı $m \cdot n$ yolla yapılabilir.
:::

::: proof
İşin tamamını yapmanın yollarını ilk adıma göre gruplara ayırın. İlk adımı yapmanın her yolu için bir tane olmak üzere $m$ grup vardır. Her grupta ilk adım sabittir ve ikinci adım $n$ yolla yapılabilir, bu yüzden her grubun $n$ üyesi vardır. İki farklı grubun ortak üyesi yoktur, çünkü ilk adımları farklıdır. Bu yüzden toplam, $m$ terimli $n + n + \dots + n$ olur ve bu $m \cdot n$ eder.
:::

Bu kurala **çarpma yoluyla sayma ilkesi** denir. Koşulu “ilk adımı yapmanın her yolu için” der. İkinci adımın seçenekleri, Mai'nin kartlarında olduğu gibi ilk adıma göre değişebilir ama sayıları aynı kalmalıdır.

## İkiden fazla seçim

::: corollary cor:mpr-steps (Çok adımlı iş)
Bir iş $k$ adımda yapılıyor. İlk adım $n_1$ yolla yapılabilir. $j = 2, \dots, k$ için, önceki adımların yapılış biçiminin her biri için $j$. adım $n_j$ yolla yapılabilir. O hâlde işin tamamı $n_1 \cdot n_2 \cdots n_k$ yolla yapılabilir.
:::

::: proof
S20'deki gibi $k$ üzerinden tümevarım kullanırız. $k = 1$ için ispatlanacak bir şey yoktur. Önermenin $k$ adım için doğru olduğunu varsayalım ve $k + 1$ adımlı bir iş alalım. İlk $k$ adımı tek bir adım sayın. Önerme $k$ adım için doğru olduğundan bu adım $n_1 \cdots n_k$ yolla yapılabilir. Bunların her biri için son adım $n_{k+1}$ yolla yapılabilir. @thm:mpr-product gereğince iş $(n_1 \cdots n_k) \cdot n_{k+1}$ yolla yapılabilir.
:::

::: example ex:mpr-codes (Kapıdaki şifreler)
Bir kapı kilidi, 095 ya da 777 gibi 3 rakamlı bir şifreyle açılıyor. Her rakam, 0'dan 9'a kadar olan 10 rakamdan herhangi biri olabilir, bu yüzden şifre $10 \cdot 10 \cdot 10 = 1000$ yolla seçilebilir. Bunlar 000'dan 999'a kadar olan dizgilerdir.

Üç rakam farklı olmak zorundaysa ilk rakamın 10, ikinci rakamın 9, üçüncü rakamın 8 seçeneği vardır. Seçeneklerin kendisi değişse bile, önceki rakamların her seçimi için seçenek sayısı aynıdır. Bu yüzden $10 \cdot 9 \cdot 8 = 720$ şifre vardır.
:::

::: example ex:mpr-three-digit (Üç rakamı birbirinden farklı sayılar)
100'den 999'a kadar olan doğal sayılardan kaçının üç rakamı birbirinden farklıdır?

İlk rakam 0 olamaz, bu yüzden 9 seçeneği vardır. İkinci rakam 0 olabilir ama ilk rakamdan farklı olmalıdır: 9 seçenek. Üçüncü rakam ikisinden de farklı olmalıdır: 8 seçenek. Bu yüzden böyle $9 \cdot 9 \cdot 8 = 648$ sayı vardır.
:::

En güçlü koşulu olan adımla başlayın. @ex:mpr-three-digit örneğinde ilk rakam 0 olamaz. Son rakamla başlasaydık, ilk rakamın seçenek sayısı son rakamın 0 olup olmadığına bağlı olurdu ve çarpma yoluyla sayma ilkesi doğrudan uygulanamazdı.

::: pitfall pit:mpr-depends (Seçenek sayısı önceki bir adıma bağlıdır)
100'den 999'a kadar olan ve üç rakamı birbirinden farklı olan sayılardan kaçı çifttir? Tom şöyle diyor: “Son rakamın 5 seçeneği var: 0, 2, 4, 6 ya da 8. İlk rakamın 8 seçeneği var, 0 olmayacak ve son rakam olmayacak. Ortadaki rakamın da 8 seçeneği var. Demek ki $5 \cdot 8 \cdot 8 = 320$ sayı var.” Ama son rakam 0 olduğunda ilk rakamın 8 değil 9 seçeneği vardır. Seçenek sayısı önceki adıma bağlıdır, bu yüzden çarpım yanlıştır. Sonraki kısım, sayımı durumlara nasıl ayıracağınızı gösterir. Doğru sayı 328'dir.
:::

::: check chk:mpr-product
1. Bir menüde 5 giriş yemeği, 4 ana yemek ve 3 tatlı var. Üç çeşitten oluşan kaç yemek vardır?
2. 4 rakamlı kaç şifre vardır? Bunlardan kaçının dört rakamı birbirinden farklıdır?
3. 25 öğrencilik bir sınıf, iki farklı öğrenci olmak şartıyla bir başkan ve bir başkan yardımcısını kaç yolla seçebilir?
4. @ex:mpr-games örneğindeki sayımın neden bir çarpım olmadığını açıklayın.
:::

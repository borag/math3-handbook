---
title: Bir şerit ya da iki şerit
source: content/D14-computational-complexity/01-time-hierarchy/01-tihi-opening.md
source_hash: "43291520"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

F5, $\{0, 1\}$ üzerindeki palindromların kümesi için iki makine kurdu. Pal makinesinin bir şeridi vardır. İlk harfi siler, onu kelimenin sonuna taşır, son harfle karşılaştırır ve geri döner. Sonra aynısını daha kısa olan kelimeyle yapar. Uzunluğu $n$ olan bir palindrom üzerinde $\frac{(n+1)(n+2)}2 + 1$ adım atar (@prop:turm-palindromes). Pal2 makinesinin iki şeridi vardır. Kelimeyi ikinci şeridine kopyalar, birinci şeritte geri döner ve iki şeridi zıt yönlerde okur. Bu $3n + 4$ adım sürer (@sec:turm-variants).

::: example ex:tihi-palindromes (İki makine ve bin harf)
Uzunluğu $n = 1000$ olan bir palindrom alın. Pal $\frac{1001 \cdot 1002}2 + 1 = 501\,502$ adım atar. Pal2 ise $3 \cdot 1000 + 4 = 3004$ adım atar.
:::

Tek şeritli daha akıllı bir makine bunu düzeltemez. @thm:kolm-palindromes gereğince, böyle her makinede ve $4$'ün böldüğü bütün büyük $n$ sayıları için, uzunluğu $n$ olan bazı palindromlar en az bir sabit çarpı $n^2$ adıma mal olur. Demek ki “palindromlar $n^2$ zaman gerektirir” önermesi tek şeritli makineler için doğru, iki şeritli makineler için yanlıştır. Zaman hakkındaki bir önerme ancak makineleri sabitledikten sonra anlam kazanır.

*Bir zaman sınırı neye bağlıdır?* Şerit sayısı önemlidir; belki alfabenin büyüklüğü ya da $3n$ adım ile $30n$ adım arasındaki fark da önemlidir. @sec:tihi-machines bu cildin makinelerini sabitler ve sabit çarpanların önemli olmadığını gösterir. @sec:tihi-universal gereğince, yüz şerit iki şeride göre en çok logaritmik bir çarpan kazandırır.

*Daha çok zaman daha çok kümeye karar verir mi?* Bir ispat, hiçbir makinenin daha kısa olan zamanda karar vermediği bir küme bulmalıdır. Durma kümesi için F5 bir köşegen kullandı: her makinenin yaptığının tersini bir kez yapan bir makine (@thm:halt-halting). Burada köşegen makinesi ayrıca zamanında durmalıdır. Bu yüzden verilen herhangi bir makineyi fazla kayıp olmadan çalıştırmak zorundadır ve bir saate ihtiyacı vardır.

::: check chk:tihi-opening
1. Pal ve Pal2, uzunluğu $100$ olan bir palindrom üzerinde kaç adım atar?
2. Palindromlar üzerinde Pal2 hangi uzunluktan itibaren Pal'dan daha hızlıdır?
3. Bir küme için bir makinenin yavaş olduğunu bilmek neden yeterli değildir?
:::

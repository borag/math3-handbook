---
title: Eşitsizlikleri çözmek
source: content/S11-expressions-and-equations/10-inequalities/03-solving-inequalities.md
source_hash: "d8728a48"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir sayı tutun. Onu $3$ ile çarpın ve $4$ çıkarın. Sonuç $11$'den küçüktür. Hangi sayıları tutmuş olabilirsiniz? Sembollerle soru $3x - 4 < 11$ şeklindedir. $2$ sayısı sağlar, çünkü $3 \cdot 2 - 4 = 2 < 11$. $6$ sayısı sağlamaz, çünkü $3 \cdot 6 - 4 = 14$. Bütün sayıları bulmak için @sec:moves-that-keep-the-order içindeki işlemleri kullanırız.

::: definition def:ine-linear (Birinci dereceden eşitsizlik)
$x$ değişkenine bağlı **birinci dereceden eşitsizlik**, iki tarafı da $x$ değişkenine bağlı [[linear-expression|birinci dereceden ifadeler]] olan bir eşitsizliktir. Birinci dereceden bir eşitsizliği çözmek, onun [[solution-set|çözüm kümesini]] bulmaktır.
:::

::: lean def:ine-linear
:::

Buna göre $3x - 4 < 11$, $-2x + 1 \ge 7$ ve $5 - x \ge 2x + 8$ birinci dereceden eşitsizliklerdir. Bunları birinci dereceden denklemleri çözdüğümüz gibi çözeriz, yalnızca bir ek kural vardır: iki tarafı negatif bir sayıyla çarptığınızda ya da negatif bir sayıya böldüğünüzde eşitsizliğin yönü değişir.

::: example ex:ine-solve-1 ($3x - 4 < 11$ eşitsizliğini çözün)
Adım 1. Her iki tarafa $4$ ekleyin: $3x < 15$.

Adım 2. Her iki tarafı $3$'e bölün. $3$ sayısı pozitif olduğu için eşitsizliğin yönü aynı kalır: $x < 5$.

Adım 3. Çözüm kümesini çizin. Bu, $5$'in solundaki ışındır ve $5$'te içi boş bir nokta vardır, çünkü $5 < 5$ yanlıştır.

Adım 4. İçeriden bir sayıyı ve dışarıdan bir sayıyı kontrol edin. $x = 2$ için: $3 \cdot 2 - 4 = 2$ ve $2 < 11$ doğrudur. $x = 6$ için: $3 \cdot 6 - 4 = 14$ ve $14 < 11$ yanlıştır.
:::

@fig:ine-solve-1 sonucu gösteriyor. Doğru bir cümle veren deneme sayısı dolu bir üçgenle işaretlenir. Yanlış bir cümle veren deneme sayısı ise beyaz bir üçgenle işaretlenir.

::: figure fig:ine-solve-1 {fig=s11-ine-solve-1 width=0.75}
$3x - 4 < 11$ eşitsizliğinin çözüm kümesi $x < 5$ ışınıdır. $2$ deneme sayısı içeridedir ve cümleyi doğru yapar. $6$ deneme sayısı dışarıdadır ve cümleyi yanlış yapar.
:::

::: example ex:ine-solve-2 ($-2x + 1 \ge 7$ eşitsizliğini çözün)
Adım 1. Her iki taraftan $1$ çıkarın: $-2x \ge 6$.

Adım 2. Her iki tarafı $-2$'ye bölün. $-2$ sayısı negatif olduğu için eşitsizliğin yönünü değiştirin: $x \le -3$.

Adım 3. @fig:ine-solve-2 içindeki gibi, $-3$'ün solundaki ışını, $-3$'te içi dolu bir noktayla çizin.

Adım 4. Kontrol edin. $x = -5$ için: $-2 \cdot (-5) + 1 = 11$ ve $11 \ge 7$ doğrudur. $x = 0$ için: $-2 \cdot 0 + 1 = 1$ ve $1 \ge 7$ yanlıştır. Sınır sayısı $x = -3$ için: $-2 \cdot (-3) + 1 = 7$ ve $7 \ge 7$ doğrudur, bu yüzden noktanın içi doludur.
:::

::: figure fig:ine-solve-2 {fig=s11-ine-solve-2 width=0.75}
$-2x + 1 \ge 7$ eşitsizliğinin çözüm kümesi $x \le -3$ ışınıdır. $-5$ deneme sayısı içeride, $0$ deneme sayısı dışarıdadır.
:::

$x$ iki tarafta da bulunduğunda, önce $x$'li terimleri bir tarafta toplayın. Bunları $x$'in katsayısının pozitif kaldığı tarafta toplayın. Böylece negatif bir sayıya bölmeniz gerekmez.

::: example ex:ine-solve-3 ($5 - x \ge 2x + 8$ eşitsizliğini çözün)
Adım 1. Her iki tarafa $x$ ekleyin: $5 \ge 3x + 8$.

Adım 2. Her iki taraftan $8$ çıkarın: $-3 \ge 3x$.

Adım 3. Her iki tarafı $3$'e bölün: $-1 \ge x$. İfadeyi harften başlayarak okuyun: $x \le -1$.

Adım 4. Kontrol edin. $x = -2$ için: sol taraf $7$, sağ taraf $4$ olur ve $7 \ge 4$ doğrudur. $x = 0$ için: sol taraf $5$, sağ taraf $8$ olur ve $5 \ge 8$ yanlıştır.
:::

Birinci dereceden bir eşitsizliğin çözüm kümesi çoğunlukla bir ışındır. $x^2 < 4$ eşitsizliği birinci dereceden değildir, çünkü $x^2$ birinci dereceden bir ifade değildir. Çözümleri, $-1.5$, $0$ ve $1.9$ gibi $-2$ ile $2$ arasındaki sayılardır. $-3$ ve $3$ sayıları çözüm değildir, çünkü $9 < 4$ yanlıştır. Bu yüzden çözüm kümesi bir ışın değildir ve bu kısımdaki işlemlerle bulunamaz.

::: pitfall pit:ine-boundary-only (Yalnızca sınır sayısını kontrol etmek)
$3x - 4 < 11$ için sınır sayısı $5$'tir. $5$'te yapılan kontrol $11 < 11$ verir ve bu yanlıştır. Bu, noktanın içinin boş olduğunu söyler ama ışının yönünü söylemez. $x < 5$ ve $x > 5$ cevaplarının ikisinde de $5$'te içi boş bir nokta vardır. Yönü bulmak için ışının içinden bir sayıyı ve dışından bir sayıyı kontrol edin.
:::

::: check chk:ine-solve
1. $4x + 3 \le 19$ eşitsizliğini çözün ve çözüm kümesini çizin.
2. $7 - 3x > 1$ eşitsizliğini çözün.
3. $2x - 5 \ge 4x + 1$ eşitsizliğini çözün.
4. $3x - 4 < 11$ için $4.9$ bir çözüm müdür?
:::

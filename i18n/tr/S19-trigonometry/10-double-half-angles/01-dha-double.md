---
title: İki kat açı
source: content/S19-trigonometry/10-double-half-angles/01-dha-double.md
source_hash: "290af0bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Toplam formülleri bütün $a$ ve $b$ açıları için geçerlidir, $b = a$ olduğunda da. O zaman $a + b = 2a$ olur ve $\sin(a + b)$ ile $\cos(a + b)$ formülleri $\sin 2a$ ve $\cos 2a$ için formüllere dönüşür.

## Formüller

::: theorem thm:dha-double (İki kat açı formülleri)
Her $a$ açısı için şu eşitlikler geçerlidir:
$$ \sin 2a = 2\sin a \cos a , \qquad \cos 2a = \cos^2 a - \sin^2 a = 2\cos^2 a - 1 = 1 - 2\sin^2 a . $$ {#eq:dha-double}
$\tan a$ ile $\tan 2a$ tanımlı ise şu eşitlik de geçerlidir:
$$ \tan 2a = \frac{2\tan a}{1 - \tan^2 a} . $$ {#eq:dha-tan-double}
:::

::: proof
@eq:afm-addition içinde $b = a$ koyun:
$$ \begin{gathered} \sin 2a = \sin a \cos a + \cos a \sin a = 2\sin a \cos a , \\ \cos 2a = \cos a \cos a - \sin a \sin a = \cos^2 a - \sin^2 a . \end{gathered} $$
$\sin^2 a$ yerine $1 - \cos^2 a$ yazarsanız $2\cos^2 a - 1$ elde edersiniz. $\cos^2 a$ yerine $1 - \sin^2 a$ yazarsanız $1 - 2\sin^2 a$ elde edersiniz. Tanjant için, @thm:afm-tangent içindeki $\tan(a + b)$ formülünde $b = a$ koyun.
:::

Bunlar **iki kat açı formülleri**dir. Bazı okul kitapları bu formüllere yarım açı formülleri der. Bölümün girişinde ilk formül alanlarla ispatlanmıştı, ama yalnızca $0 < 2a < \pi$ için. Buradaki ispat her açı için geçerlidir, negatif açılar ve tam dönüşten büyük açılar için de.

İki kat açının kosinüsünün üç biçimi vardır. Verilere uyan biçimi seçin. Yalnızca $\cos a$ biliyorsanız $2\cos^2 a - 1$ biçimini kullanın. Yalnızca $\sin a$ biliyorsanız $1 - 2\sin^2 a$ biçimini kullanın. Öbür fonksiyona ihtiyacınız olmaz, onun işaretine de ihtiyacınız olmaz.

::: example ex:dha-from-sine (Sinüsten iki kat açıya)
$\frac{\pi}{2} < a < \pi$ için $\sin a = \frac35$ olsun. $\sin 2a$, $\cos 2a$ ve $\tan 2a$ değerlerini bulun.

$a$ açısı ikinci bölgededir, bu yüzden $\cos a < 0$ ve $\cos a = -\sqrt{1 - \frac{9}{25}} = -\frac45$ olur. O zaman şunlar bulunur:
$$ \sin 2a = 2 \cdot \frac35 \cdot \left(-\frac45\right) = -\frac{24}{25} , \qquad \cos 2a = 1 - 2 \cdot \frac{9}{25} = \frac{7}{25} , \qquad \tan 2a = \frac{\sin 2a}{\cos 2a} = -\frac{24}{7} . $$
İşaretleri kontrol edin: $\pi < 2a < 2\pi$ olduğu için $\sin 2a$ negatif olmalıdır. Üçüncü formülle kontrol edin: $\tan a = -\frac34$ ve $\frac{2 \cdot (-3/4)}{1 - 9/16} = \frac{-3/2}{7/16} = -\frac{24}{7}$.
:::

::: example ex:dha-square-sum (Bir toplamın karesi)
Her $x$ için şu eşitlik geçerlidir:
$$ (\sin x + \cos x)^2 = \sin^2 x + 2\sin x \cos x + \cos^2 x = 1 + \sin 2x . $$
Yani $\sin x + \cos x = \frac12$ ise $1 + \sin 2x = \frac14$ ve $\sin 2x = -\frac34$ olur. $x$'i bulmadan $\sin 2x$'i bulduk.
:::

::: example ex:dha-four (Bir açının dört katının kosinüsü)
$c = \cos a$ yazın. İki kat açı formülünü iki kez kullanın:
$$ \cos 4a = 2\cos^2 2a - 1 = 2\left(2c^2 - 1\right)^2 - 1 = 8c^4 - 8c^2 + 1 . $$
$a = 60^\circ$ ile deneyin: o zaman $c = \frac12$ ve $8 \cdot \frac{1}{16} - 8 \cdot \frac14 + 1 = -\frac12$ olur, bu da $\cos 240^\circ$ değeridir.
:::

Aynı biçimde, her $n$ doğal sayısı için $\cos na$, $\cos a$'nın bir polinomudur. Kısım 3, $n = 3$ için polinomu bulur.

::: pitfall pit:dha-double (Açıyı iki katına çıkarmak)
$\sin 2x = 2\sin x$ ve $\cos 2x = 2\cos x$ kuralları yanlıştır. $x = 90^\circ$ ile deneyin: $\sin 180^\circ = 0$ ama $2\sin 90^\circ = 2$. 2 çarpanı $\sin x$'in önüne değil, $\sin x \cos x$ çarpımının önüne gelir.
:::

::: check chk:dha-double
1. $0 < a < \frac{\pi}{2}$ için $\cos a = \frac{5}{13}$ olsun. $\sin 2a$ ve $\cos 2a$ değerlerini bulun.
2. $2\sin 75^\circ \cos 75^\circ$ ve $\cos^2 15^\circ - \sin^2 15^\circ$ ifadelerinin değerlerini bulun.
3. Her $x$ için $(\cos x - \sin x)(\cos x + \sin x) = \cos 2x$ olduğunu gösterin.
:::

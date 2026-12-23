---
title: '$\sqrt p$ ne kadar büyüktür?'
source: content/T5-local-fields/05-extensions/01-lext-opening.md
source_hash: "e07824c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2$-adik mutlak değerin $\mathbb{Q}_2(\sqrt2)$'ye genişlediğini varsayın. O zaman $\lvert \sqrt2 \rvert = 2^{-1/2}$ olduğunu gördük. $\lvert 1 + \sqrt2 \rvert$ nedir? $1 + \sqrt2$'nin, $\mathbb{Q}_2$'de olup bunu belirleyecek bir kuvveti yoktur. Ama bir çarpım vardır:
$$ (1 + \sqrt2)(1 - \sqrt2) = -1 . $$
Cismin $\sigma: \sqrt2 \mapsto -\sqrt2$ otomorfizması vardır. Bir elemanın büyüklüğü $\sigma$ altında değişmiyorsa $\lvert 1 + \sqrt2 \rvert^2 = \lvert -1 \rvert = 1$, dolayısıyla $\lvert 1 + \sqrt2 \rvert = 1$ olur. Aynı biçimde $(2 + \sqrt2)(2 - \sqrt2) = 2$, $\lvert 2 + \sqrt2 \rvert = 2^{-1/2}$ verir.

Genel olarak bu düşünce şu formülü verir:
$$ \lvert a + b\sqrt2 \rvert = \lvert a^2 - 2b^2 \rvert^{1/2} , \qquad a, b \in \mathbb{Q}_2 . $$ {#eq:lext-quadratic}
Bu bir mutlak değer midir? Çarpım kuralı geçerlidir, çünkü norm çarpımsaldır. Üçgen eşitsizliği formülde görünmez. Burada onu elle ispatlayabiliriz. $a^2$'nin değerlemesi çift sayı, $2b^2$'ninki tek sayıdır. Demek ki iki sayının büyüklükleri farklıdır ve şu geçerlidir:
$$ \lvert a + b\sqrt2 \rvert = \max(\lvert a \rvert, \; 2^{-1/2}\lvert b \rvert) . $$
Bu fonksiyon güçlü üçgen eşitsizliğini bile sağlar.

::: pitfall pit:lext-formula (Formül tam bir cisim gerektirir)
Aynı formülü $\mathbb{Q}(\sqrt2)$ cismi ve $\mathbb{Q}$'nun $7$-adik mutlak değeri için alın. $3 + \sqrt2$ ve $3 - \sqrt2$'nin her ikisinin de normu $7$'dir, dolayısıyla büyüklükleri $7^{-1/2} < 1$ olurdu. Toplamları olan $6$'nın büyüklüğü $1$'dir. Demek ki formül bir mutlak değer vermez. Bunun nedeni, $\mathbb{Q}(\sqrt2)$'nin $7$-adik mutlak değeri genişleten iki mutlak değerinin olması ve formülün bunları karıştırmasıdır.
:::

Demek ki tam bir $K$ cisminin sonlu bir $L$ genişlemesi için iki sorumuz var.

1. Normlu formül her zaman bir mutlak değer verir mi?
2. $K$'nin mutlak değerini genişleten biricik mutlak değer bu mudur?

Önce ikinci soruyu cevaplıyoruz (@sec:lext-norms). Cevap yalnızca $L$'nin, tam bir cisim üzerinde sonlu boyutlu bir vektör uzayı olmasını kullanır. Birinci soru için Hensel lemması gerekir (@sec:lext-extension).

::: check chk:lext-opening
1. Büyüklük $\sqrt3 \mapsto -\sqrt3$ altında değişmiyorsa $\mathbb{Q}_2(\sqrt3)$'te $\lvert 1 + \sqrt3 \rvert$ ve $\lvert 3 + \sqrt3 \rvert$'ü hesaplayın.
2. $a, b \in \mathbb{Q}_2$ ile hangi $a + b\sqrt2$ elemanlarının büyüklüğü en çok $1$'dir?
3. $2$ sayısı $\mathbb{Z}_7$'de bir karedir. Bu, $\mathbb{Q}(\sqrt2)$ üzerinde $7$-adik mutlak değeri genişleten iki mutlak değeri nasıl verir?
:::

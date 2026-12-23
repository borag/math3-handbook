---
title: "Yitirilen bir birebirlik ve yitirilen bir örtenlik"
source: content/A10-homological-algebra/05-ext-tor/01-exto-opening.md
source_hash: "ad72d9a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki eleman, iki kez

Değişmeli grupların şu kısa tam dizisiyle başlayalım:
$$ 0 \to \mathbb{Z} \xrightarrow{\ 6\ } \mathbb{Z} \to \mathbb{Z}/6 \to 0 . $$ {#eq:exto-opening}
$\mathbb{Z}/4$ grubuna ait iki funktör uygulayın.

*Tensör çarpımı.* Bu funktör sağdan tamdır ve ilk dönüşüm $\mathbb{Z}/4$ üzerinde $6$ ile çarpma olur. Bu, $2$ ile çarpmadır, dolayısıyla çekirdeği $\{0, 2\}$'dir. Bir birebirlik yitirilmiştir ve kaybın iki elemanı vardır.

*$\mathbb{Z}/4$'ten çıkan homomorfizmalar.* $\operatorname{Hom}(\mathbb{Z}/4, -)$ funktörü soldan tamdır. Burada $\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}) = 0$'dır ve $\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}/6)$'nın iki elemanı vardır: $0$ ve $g(1) = 3$ olan $g$. Demek ki $g$, $\mathbb{Z}$'ye kaldırılamaz. Bir örtenlik yitirilmiştir ve koçekirdeğin iki elemanı vardır.

@fig:exto-opening içindeki resim ikisini de gösterir. Bunlar aynı iki eleman mıdır?

## Yitirilen homomorfizmanın kurduğu şey

$\mathbb{Z} \times \mathbb{Z}/4$ içinde, $\mathbb{Z}/6$'ya giden iki dönüşümün uyuştuğu çiftleri toplayın:
$$ E = \{(y, a) \in \mathbb{Z} \times \mathbb{Z}/4 : y \equiv 3a \bmod 6\} . $$
$(y, a) \mapsto a$ dönüşümü örtendir ve çekirdeği $6\mathbb{Z}$'dir. Demek ki $E$, bir $0 \to \mathbb{Z} \to E \to \mathbb{Z}/4 \to 0$ [[module-extension|genişlemesidir]]. Onu parçalayan bir $\mathbb{Z}/4 \to E$ homomorfizması, $g$'nin $\mathbb{Z}$'ye bir kaldırmasıdır ve böyle bir kaldırma yoktur.

$E$ hangi gruptur? $u \equiv a \bmod 2$ olmak üzere $y = 3u$'dur. Her eleman $u(3, 1) + (0, a - u)$'dur ve $a - u$ çift sayıdır. Demek ki $E$, $(3, 1)$'in ürettiği $\mathbb{Z}$ ile mertebesi $2$ olan $\{0, (0, 2)\}$ grubunun toplamıdır. Dolayısıyla $E \cong \mathbb{Z} \oplus \mathbb{Z}/2$'dir ve bu, $\mathbb{Z} \oplus \mathbb{Z}/4$ değildir. Yitirilen örtenlik yeni bir grup kurar.

## Üç soru

1. $\mathbb{Z} \otimes N \to \mathbb{Z} \otimes N$'nin soluna ne gelir ve $\operatorname{Hom}(M, \mathbb{Z}/6)$'nın sağına ne gelir? Adları Bölüm 4 verir: $\otimes$'in sol türetilmiş funktörleri ve $\operatorname{Hom}$'un sağ türetilmiş funktörleri. Bunlar Tor (@sec:exto-tor) ve Ext'tir (@sec:exto-ext). İki kayıp da $6$'nın bir $\mathbb{Z}/4$ grubu üzerindeki çekirdeğidir (@ex:exto-opening).
2. İşin içine iki modül girer ve birincisinin ya da ikincisinin çözülümünü alabiliriz. Sonuç aynı mıdır?
3. $\operatorname{Ext}^1$'in her elemanı bir genişlemeden gelir mi ve $\operatorname{Ext}^n$'nin elemanları neyi betimler? Cevaplar @sec:exto-extensions ve @sec:exto-yoneda kısımlarındadır.

::: check chk:exto-opening
1. $\mathbb{Z}/4$ yerine $\mathbb{Z}/5$ koyun. İki kayıp nedir?
2. $\mathbb{Z}/4$ yerine $\mathbb{Z}/6$ koyun. İki kaybı da bulun, $\mathbb{Z}/6$'nın $g = 1$ birim dönüşümü için $E$ grubunu da bulun.
:::

---
title: İkinci ve üçüncü izomorfizma teoremleri
source: content/A2-advanced-linear-algebra/02-quotients/04-quo-more-isomorphisms.md
source_hash: "3ad30608"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birinciden iki izomorfizma daha çıkar. Bunlar toplamların bölüm uzaylarını ve bölüm uzaylarının bölüm uzaylarını karşılaştırır. İkisi de çekirdeği ve görüntüsü uygun olan bir dönüşüm bulmaktan gelir.

## İkinci izomorfizma teoremi

::: theorem thm:quo-second-isomorphism (İkinci izomorfizma teoremi)
$U$ ve $W$, $V$'nin alt uzayları olsun. O zaman $u + (U \cap W) \mapsto u + W$ bir izomorfizmadır:
$$ U / (U \cap W) \cong (U + W) / W . $$ {#eq:quo-second-iso}
:::

::: proof
$T \colon U \to (U + W)/W$ dönüşümü $u$'yu $u + W$'ye göndersin. Bu dönüşüm doğrusaldır, çünkü $U + W$'nin bölüm dönüşümünün $U$'ya kısıtlamasıdır. Örtendir: $(u + w) + W$ yan kümesi $u + W$'ye eşittir, çünkü $w$, $W$ içindedir. Çekirdeği, $U$ içinde olup $W$ içinde de bulunan $u$'ların kümesidir, yani $U \cap W$. Şimdi @thm:quo-first-isomorphism uygulayın.
:::

::: lean thm:quo-second-isomorphism
:::

Teorem şunu söyler: $W$'ye $U$'yu eklemek, $U$'nun $W$'nin dışında kalan kısmı kadar ekler. Sonlu boyutta @thm:quo-dimension, @eq:quo-second-iso izomorfizmasını şuna çevirir:
$$ \dim U - \dim (U \cap W) = \dim (U + W) - \dim W , $$
bu da A1'deki toplamlar için boyut formülüdür (@thm:dimension-of-sum). @fig:quo-diamond içindeki resim dört uzayı ve teoremin eşleştirdiği iki bölüm uzayını çiziyor.

::: figure fig:quo-diamond {fig=a2-quo-diamond width=0.8}
İkinci izomorfizma teoreminin dört alt uzayı. Her ayrıt daha büyük bir uzaya çıkar. Birinci renkteki iki ayrıt izomorf bölüm uzayları taşır: $U/(U \cap W) \cong (U + W)/W$. $U$ ile $W$'nin yerini değiştirmek diğer iki ayrıt için aynısını verir.
:::

::: example ex:quo-two-planes (Uzayda iki düzlem)
$U$ ve $W$, $\mathbb{R}^3$'te 0'dan geçen iki farklı düzlem olsun. Bunlar bir $L = U \cap W$ doğrusunda kesişir ve $U + W = \mathbb{R}^3$'tür. Teorem $U/L \cong \mathbb{R}^3/W$ der. İki taraf da doğrudur: $L$'nin $U$'daki yan kümeleri $U$'nun $L$'ye paralel doğrularıdır, $W$'nin yan kümeleri ise $W$'ye paralel düzlemlerdir. $U$'nun $L$'ye paralel her doğrusu, $W$'ye paralel tek bir düzlemin içindedir.
:::

## Üçüncü izomorfizma teoremi

::: theorem thm:quo-third-isomorphism (Üçüncü izomorfizma teoremi)
$U \subseteq W$, $V$'nin alt uzayları olsun. O zaman $W/U$, $V/U$'nun bir alt uzayıdır ve $(v + U) + W/U \mapsto v + W$ bir izomorfizmadır:
$$ (V/U) / (W/U) \cong V/W . $$ {#eq:quo-third-iso}
:::

::: proof
$w \in W$ için $w + U$ yan kümelerinden oluşan $W/U$ kümesi, $V/U$'nun işlemleri altında kapalıdır, dolayısıyla bir alt uzaydır. $T \colon V/U \to V/W$ dönüşümü $v + U$'yu $v + W$'ye göndersin. Bu dönüşüm iyi tanımlıdır; bunu @thm:quo-universal teoremini $V \to V/W$ bölüm dönüşümüne uygulayarak görürüz, çünkü $U \subseteq W$ olduğundan bu dönüşüm $U$ üzerinde sıfırdır. Dönüşüm örtendir. Çekirdeği, $v \in W$ olan $v + U$ yan kümelerinin kümesidir, yani $W/U$. Şimdi @thm:quo-first-isomorphism uygulayın.
:::

::: lean thm:quo-third-isomorphism
:::

Sözle: önce $U$'ya, sonra $W$'nin görüntüsüne göre bölüm almak, doğrudan $W$'ye göre bölüm almakla aynıdır. @fig:quo-third-isomorphism içindeki resim üç dönüşümü gösteriyor.

::: figure fig:quo-third-isomorphism {fig=a2-quo-third-isomorphism width=0.8}
Üçüncü izomorfizma teoremi. $V$'den çıkan iki bölüm dönüşümü ile çekirdeği $W/U$ olan $V/U \to V/W$ dönüşümü, değişmeli bir üçgen oluşturur: $q_U$'dan sonra sağ kenardan inmek $q_W$ ile aynıdır.
:::

## Bir bölüm uzayının alt uzayları

@thm:quo-third-isomorphism ispatında, $U$ ile $V$ arasındaki her $W$ alt uzayının $V/U$'nun $W/U$ alt uzayını verdiği kullanıldı. $V/U$'nun her alt uzayı bu biçimdedir.

::: theorem thm:quo-correspondence (Bir bölüm uzayının alt uzayları)
$U$, $V$'nin bir alt uzayı ve $q \colon V \to V/U$ bölüm dönüşümü olsun. $W \mapsto W/U = q(W)$ ve $S \mapsto q^{-1}(S)$ dönüşümleri, $V$'nin $U$'yu içeren $W$ alt uzayları ile $V/U$'nun $S$ alt uzayları arasında birbirinin tersi olan birebir örten eşlemelerdir. İçermeyi korurlar.
:::

::: proof
$q$ doğrusal olduğundan $q^{-1}(S)$ ters görüntüsü bir alt uzaydır. Bu alt uzay $U = q^{-1}(0)$'ı içerir. $q$ örten olduğundan $q(q^{-1}(S)) = S$ olur. $W$, $U$'yu içeriyorsa $q^{-1}(q(W))$, bir $w \in W$ için $v + U = w + U$ olan $v$'lerin kümesidir, yani $v \in w + U \subseteq W$. Dolayısıyla $q^{-1}(q(W)) = W$. Görüntüler ve ters görüntüler gibi, iki dönüşüm de içermeyi korur.
:::

::: lean thm:quo-correspondence
:::

Demek ki $V/U$'nun alt uzayları, $V$'nin alt uzaylarından $U$'nun üstünde kalan kısmın bir kopyasıdır. Örneğin bir $L$ doğrusu için $\mathbb{R}^3/L$'nin doğruları, $\mathbb{R}^3$'ün $L$'yi içeren düzlemlerine karşılık gelir.

::: check chk:quo-more-isomorphisms
1. $\mathbb{R}^4$'te $U$, $e_1, e_2$ ile; $W$ ise $e_2, e_3$ ile gerilsin. @eq:quo-second-iso bağıntısının iki tarafının boyutlarını bulun.
2. $W$ bir düzlem olduğunda, $\mathbb{R}^3$'ün hangi alt uzayları $\mathbb{R}^3/W$'nin alt uzaylarına karşılık gelir?
:::

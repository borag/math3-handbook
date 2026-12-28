---
title: Bir cebirli iki grup
source: content/F14-monoidal-categories/04-hopf-algebras/01-hpfm-opening.md
source_hash: "6547bb13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$ sonlu bir grup ve $K$ bir cisim olsun. $K[G]$ [[group-algebra|grup cebirinin]] tabanı $G$'nin elemanları, çarpımı ise $G$'nin çarpımıdır (@def:lmod-group-algebra). $K[G]$, $G$ grubunu bilir mi?

## Bir cebir

$K = \mathbb{C}$ ve bir $g$ üreteciyle ve $1, g, g^2, g^3$ elemanlarıyla yazılan $G = \mathbb{Z}/4$ alın. $\mathbb{Z}/4$'ten $\mathbb{C}^\times$'a giden bir homomorfizma $g$'yi, $k = 0, 1, 2, 3$ için dört $i^k$ sayısından birine gönderir. Bir $\mathbb{C}[\mathbb{Z}/4] \to \mathbb{C}$ cebir homomorfizmasına genişler. Dördü birlikte şunu verir:
$$ F \colon \mathbb{C}[\mathbb{Z}/4] \to \mathbb{C}^4 , \qquad F(g^j) = (1, \, i^j, \, i^{2j}, \, i^{3j}) . $$
$F$'nin matrisinin elemanları $i^{jk}$'dir ve bu, dört farklı sayı için bir Vandermonde matrisidir. Demek ki $F$ bir cebir izomorfizmasıdır.

İkinci grup $\mathbb{Z}/2 \times \mathbb{Z}/2$'nin üreteçleri $a$ ve $b$, elemanları $1, a, b, ab$'dir. $\mathbb{C}^\times$'a giden bir homomorfizma iki işaretin bir seçimidir ve yine dört tane vardır. Bunlar şunu verir:
$$ F' \colon \mathbb{C}[\mathbb{Z}/2 \times \mathbb{Z}/2] \to \mathbb{C}^4 , \qquad F'(a) = (1, -1, 1, -1) , \quad F'(b) = (1, 1, -1, -1) . $$
$F'(1)$, $F'(a)$, $F'(b)$ ve $F'(ab) = (1, -1, -1, 1)$ vektörleri birbirine diktir, dolayısıyla $F'$ de bir izomorfizmadır. Buna göre cebir olarak
$$ \mathbb{C}[\mathbb{Z}/4] \cong \mathbb{C}^4 \cong \mathbb{C}[\mathbb{Z}/2 \times \mathbb{Z}/2] $$
olur. Gruplar izomorf değildir, çünkü yalnızca $\mathbb{Z}/4$'ün mertebesi 4 olan bir elemanı vardır.

## Grubu gören bir dönüşüm

Grup tabandı ve izomorfizma taban vektörlerini karıştırdı. Bu yüzden tabanı bir doğrusal dönüşümle kaydederiz. Şöyle tanımlayalım:
$$ \Delta \colon K[G] \to K[G] \otimes K[G] , \qquad \Delta(g) = g \otimes g \quad \text{şunlar için: } g \in G . $$ {#eq:hpfm-group-coproduct}
Genel bir eleman üzerinde $\Delta\bigl( \sum_g c_g g \bigr) = \sum_g c_g \, g \otimes g$ elde ederiz. Bu, $x$'lerin çoğu için $x \otimes x$ değildir. Sonraki örnek hangi $x$ için öyle olduğunu gösterir.

::: example ex:hpfm-two-groups (Cebirin içindeki grup)
$x = c_0 1 + c_1 g + c_2 g^2 + c_3 g^3$, $\mathbb{C}[\mathbb{Z}/4]$ içinde, $x \neq 0$ ve $\Delta(x) = x \otimes x$ olan bir eleman olsun. O zaman
$$ \sum_j c_j \, g^j \otimes g^j = \sum_{j, k} c_j c_k \, g^j \otimes g^k . $$
olur. 16 tane $g^j \otimes g^k$ vektörü bir tabandır. Katsayıları karşılaştırın. $j \neq k$ için $c_j c_k = 0$ elde ederiz, dolayısıyla en çok bir $c_j$ sıfırdan farklıdır. $j = k$ için $c_j^2 = c_j$ elde ederiz, dolayısıyla bu $c_j$ 1'dir. Buna göre $x$; $1, g, g^2, g^3$ elemanlarından biridir.

Aynı argüman $\mathbb{C}[\mathbb{Z}/2 \times \mathbb{Z}/2]$ içinde dört $1, a, b, ab$ elemanını verir. Her iki durumda da $\Delta(x) = x \otimes x$ denkleminin $x \neq 0$ olan çözümleri, çarpımıyla birlikte gruptur.
:::

Demek ki cebir ile $\Delta$'nın oluşturduğu ikili grubu bilir. İki cebir arasındaki hiçbir izomorfizma $\Delta$'yı korumaz. Biri korusaydı çözümleri çözümlere gönderirdi ve iki grup izomorf olurdu.

$\Delta$ nasıl bir dönüşümdür? @eq:hpfm-group-coproduct içinde üç olgu görülür. $\Delta$'yı sol ya da sağ çarpana bir daha uygularsak her iki seferde de $g \otimes g \otimes g$ elde ederiz. Sonra bir çarpanı 1'e gönderirsek $g$'ye geri döneriz. Ayrıca $\Delta(gh) = \Delta(g) \Delta(h)$'dir. İlk iki olgu, bir monoidin baş aşağı çevrilmiş yasalarıdır; üçüncüsü ise $\Delta$'nın bir cebir dönüşümü olduğunu söyler. Sonraki üç kısım bunu önce çarpım için, sonra koçarpım için, sonra da ikisi için birden kesinleştirir. @sec:hpfm-antipode, $g \mapsto g^{-1}$ tersini ekler.

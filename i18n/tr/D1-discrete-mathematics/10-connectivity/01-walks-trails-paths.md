---
title: Yürüyüşler, patikalar, yollar ve döngüler
source: content/D1-discrete-mathematics/10-connectivity/01-walks-trails-paths.md
source_hash: "ef4cc5b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizgede gezen kişi bir köşeden bir komşusuna, sonra o komşunun bir komşusuna geçer ve böyle sürer. Geçtiği köşelerin listesi bir yürüyüştür. Bu kısım, yürüyüşlerin türlerini nelerin tekrarlanabildiğine göre adlandırır ve iki köşe arasındaki her yürüyüşün, bu köşeler arasında bir yol içerdiğini gösterir.

## Dört tür yürüyüş

::: definition def:walk (Yürüyüş)
$G$ bir çizge ve $k \ge 0$ olsun. Her $i = 1, \dots, k$ için $v_{i-1} v_i$ bir ayrıt olan $W = (v_0, v_1, \dots, v_k)$ köşe listesine $G$ içinde $k$ uzunluğunda bir **yürüyüş** (walk) denir. Bu, $v_0$ köşesinden $v_k$ köşesine bir yürüyüştür ve $v_{i-1} v_i$ ayrıtları onun adımlarıdır. $v_k = v_0$ ise yürüyüş [kapalı]{.idx} olur.
:::

::: lean def:walk
:::

Uzunluk köşeleri değil, adımları sayar. Uzunluğu 0 olan bir yürüyüş, bir köşeden ve sıfır adımdan oluşur. Bir yürüyüş bir ayrıtı birkaç kez kullanabilir ve en son kullandığı ayrıt boyunca geri de dönebilir.

::: definition def:trail (Patika)
Hiçbir ayrıtı iki kez kullanmayan yürüyüşe **patika** (trail) denir: $i = 1, \dots, k$ için $v_{i-1} v_i$ ayrıtlarının hepsi farklıdır.
:::

::: lean def:trail
:::

::: definition def:path (Yol)
$v_0, v_1, \dots, v_k$ köşelerinin hepsi farklı olan yürüyüşe **yol** (path) denir.
:::

::: lean def:path
:::

::: definition def:cycle (Döngü)
$v_0, \dots, v_{k-1}$ köşelerinin hepsi farklı olan $(v_0, v_1, \dots, v_k = v_0)$ kapalı yürüyüşüne $k \ge 3$ uzunluğunda bir **döngü** (cycle) denir.
:::

::: lean def:cycle
:::

Bir yol bir patikadır: iki eşit adım, tekrarlanan bir köşe gerektirir. Uzunluğu en az 3 olduğu için bir döngü kapalı bir patikadır. Bölümün başındaki @fig:walk-trail-path içindeki resim, üç türü tek bir çizgede gösterir.

$k$ uzunluğundaki bir yolun köşeleri ve ayrıtları, $G$ içinde, Bölüm 9'daki $P_{k+1}$ yol çizgesine izomorf bir alt çizge oluşturur. Aynı biçimde $k$ uzunluğunda bir döngü, $C_k$'ye izomorf bir alt çizge verir. Yani “$G$ içinde bir yol” ile “$G$ içinde yol çizgesi olan bir alt çizge” aynı anlama gelir ve iki bakışı da kullanırız. Bir döngü köşelerinden herhangi birinde başlayabilir ve iki yönde de gidebilir: bu yolla elde ettiğimiz $2k$ liste tek bir döngüdür.

Bir döngünün uzunluğu en az 3'tür, çünkü $(u, v, u)$ kapalı yürüyüşü hiçbir yararlı anlamda döngü değildir: bir ayrıt boyunca gidip geri döner. Çoklu çizgede, $u$ ile $v$ arasındaki iki ayrıt 2 uzunluğunda bir döngü oluşturur ve bir ilmek 1 uzunluğunda bir döngüdür. Bu bölümde çizgeler, @sec:eulerian-trails dışında basittir.

## Yürüyüşlerden yollara

::: proposition prop:walk-contains-path (Yürüyüşler yol içerir)
Bir çizgede $u$ köşesinden $v$ köşesine bir yürüyüş varsa, çizgede $u$ köşesinden $v$ köşesine, köşeleri ve ayrıtları yürüyüşün köşeleri ve ayrıtları arasında olan bir yol vardır. Yolun uzunluğu en çok yürüyüşün uzunluğu kadardır.
:::

::: proof
$u$ köşesinden $v$ köşesine giden ve yalnızca verilen yürüyüşün köşelerini ve ayrıtlarını kullanan yürüyüşler arasından, uzunluğu en küçük olan birini alın: $W = (v_0, \dots, v_k)$. Köşelerinden ikisinin eşit olduğunu varsayın: $i < j$ için $v_i = v_j$. O zaman $v_i = v_j$ köşesi $v_{j+1}$ ile komşu olduğundan $(v_0, \dots, v_i, v_{j+1}, \dots, v_k)$, $u$ köşesinden $v$ köşesine giden ve uzunluğu $k - (j - i) < k$ olan bir yürüyüştür. Bu yürüyüş yalnızca $W$'nin köşelerini ve ayrıtlarını kullanır. Bu, $W$'nin seçimiyle çelişir. Demek ki $W$'nin köşelerinin hepsi farklıdır ve $W$ bir yoldur.
:::

::: lean prop:walk-contains-path
:::

İspat, yürüyüşün aynı köşeye iki uğrama arasında kalan kısmını kesip çıkarır. Hiçbir köşe iki kez görünmeyene kadar kesmeyi tekrarlayın. @fig:walk-trail-path içindeki $(1, 2, 5, 2, 3)$ yürüyüşünde 2 köşesi 1. ve 3. yerlerde görünür ve kesme $(1, 2, 3)$ yolunu verir.

Aynı fikir kapalı yürüyüşlerde döngüleri bulur. $(u, v, u)$ gösterdiği gibi, bir kapalı yürüyüşte hiç döngü olmayabilir. Uzunluğu tek sayı olan kapalı yürüyüş ise farklıdır.

::: proposition prop:conn-odd-closed-walk (Uzunluğu tek sayı olan kapalı yürüyüşler uzunluğu tek sayı olan bir döngü içerir)
Uzunluğu tek sayı olan her kapalı yürüyüş, uzunluğu tek sayı olan bir döngü içerir: döngünün köşeleri ve ayrıtları yürüyüşün köşeleri ve ayrıtları arasındadır.
:::

::: proof
$(v_0, \dots, v_k = v_0)$ kapalı yürüyüşünün uzunluğu $k$ üzerinde [[strong-induction|güçlü tümevarım]] kullanırız. Uzunluk en az 3'tür, çünkü uzunluğu 1 olan bir kapalı yürüyüş bir ilmek olurdu. $v_0, \dots, v_{k-1}$ hepsi farklıysa yürüyüş, uzunluğu tek sayı olan bir döngüdür. Değilse $0 \le i < j \le k - 1$ için $v_i = v_j$ alın. Yürüyüş iki kapalı yürüyüşe ayrılır: uzunluğu $j - i$ olan $(v_i, v_{i+1}, \dots, v_j)$ ve uzunluğu $k - (j - i)$ olan $(v_j, \dots, v_k = v_0, v_1, \dots, v_i)$. İki uzunluğun toplamı tek sayı $k$ olduğundan biri tek sayıdır ve $k$'den kısadır, en az 1'dir. Tümevarım gereğince bu yürüyüş, uzunluğu tek sayı olan bir döngü içerir.
:::

::: lean prop:conn-odd-closed-walk
:::

::: pitfall pit:conn-walk-length (Uzunluk ayrıtları sayar)
$k$ uzunluğunda bir yürüyüşün listesinde $k + 1$ eleman vardır. $P_n$ yol çizgesinin $n$ köşesi vardır ve uzunluğu $n - 1$'dir. Bir yolun adımlarını sayarken köşelerini saymayın.
:::

::: check chk:conn-walks
1. @fig:walk-trail-path içindeki çizgede $(1, 2, 3, 4, 5, 6, 1)$ bir döngü müdür? $(2, 3, 4, 5, 2, 1)$ bir patika mıdır, bir yol mudur, yoksa hiçbiri midir?
2. $(6, 5, 2, 1, 6, 5, 4)$ yürüyüşünü, @prop:walk-contains-path önermesindeki kesmeyle bir yola kısaltın.
3. $K_3$ içinde uzunluğu çift olan, döngü olmayan ve bir döngü içeren bir kapalı yürüyüş verin.
:::

---
title: "Birinci grup ve tümleyenler"
source: content/A10-homological-algebra/06-group-cohomology/04-grco-h1.md
source_hash: "1cdfe285"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yarı direkt çarpımda tümleyenler

$A$ bir $G$-modülü olsun. $E = A \rtimes G$ yarı direkt çarpımı, şu çarpımla $A \times G$ kümesidir:
$$ (a, g)(b, h) = (a + gb, \, gh) . $$ {#eq:grco-semidirect}
$E$, $(a, 1)$'lerin normal alt grubu olarak $A$'yı içerir ve $(0, g)$ elemanları $A$'nın bir tümleyenini oluşturur. Başka kaç tümleyen vardır?

::: theorem thm:grco-complements (Tümleyenler ve birinci kohomoloji grubu) {lean="none: the proof is long and is left to a later pass"}
$E = A \rtimes G$ olsun. Şu dönüşüm
$$ f \mapsto H_f = \{ (f(g), g) : g \in G \} $$
$G \to A$ çaprazlanmış homomorfizmalarından $A$'nın $E$'deki tümleyenlerine birebir örten bir dönüşümdür. $H_f$ ve $H_{f'}$ gibi iki tümleyen, ancak ve ancak $f$ ve $f'$'nin sınıfı aynıysa $E$'de eşleniktir. Demek ki $H^1(G, A)$ ile tümleyenlerin eşlenik sınıflarının kümesi arasında birebir örten bir eşleme vardır.
:::

::: proof
Bir $H$ tümleyeni $A$ ile yalnızca birim elemanda kesişir ve $AH = E$'dir. Demek ki $E \to G$ izdüşümü $H$'yi $G$'ye birebir örten biçimde gönderir ve $H$'nin her $g$ için yalnız bir $(f(g), g)$ elemanı vardır. @eq:grco-semidirect gereğince bu elemanların kümesi, ancak ve ancak $f(gh) = f(g) + gf(h)$ ise çarpma altında kapalıdır. $f$ çaprazlanmış iken bir $H_f$ kümesi bir alt gruptur: $g \mapsto (f(g), g)$ homomorfizmasının görüntüsüdür.

$a \in A$ için şunu hesaplarız:
$$ (a, 1)(f(g), g)(-a, 1) = (f(g) - (ga - a), \, g) . $$ {#eq:grco-conjugate}
Demek ki $(a, 1)$ ile eşleme $f$'yi, işaret farkıyla, $a$'nın esas çaprazlanmış homomorfizması kadar değiştirir. $E$'nin her elemanı, $a \in A$ ve $x \in H_f$ olmak üzere $(a, 1)x$'tir ve $x$, $H_f$'yi yerinden oynatmaz. Demek ki $H_f$'nin $E$'deki eşlenikleri, $f' - f$ esas olan $H_{f'}$'lerdir.
:::

::: example ex:grco-complements (Yansımalar)
$D_n = \mathbb{Z}/n \rtimes C_2$, $n \geq 3$ olmak üzere mertebesi $2n$ olan ve $s$'nin $-1$ ile etki ettiği dihedral grup olsun. Dönmelerin bir tümleyeni, bir $t$ yansıması için $\{1, t\}$'dir, dolayısıyla $n$ tümleyen vardır. @thm:grco-cyclic gereğince $\mathbb{Z}/n$ üzerinde $N = 1 + s = 0$ ve $H^1(C_2, \mathbb{Z}/n) = (\mathbb{Z}/n)/2(\mathbb{Z}/n)$'dir.

$n$ tek sayıysa bu grup $0$'dır. Demek ki bütün yansımalar eşleniktir ve her eksen çokgenin yalnız bir köşesinden geçer. $n$ çift sayıysa bu grubun iki elemanı vardır. Yansımaların iki sınıfı vardır: iki köşeden geçen eksenler ve iki kenarın orta noktalarından geçen eksenler. @fig:grco-complements içindeki resim $D_3$'ü gösterir.
:::

::: figure fig:grco-complements {fig=a10-grco-complements width=0.95}
$D_3$'te dönmelerin iki tümleyeni. Solda: $f(s) = 0$ çaprazlanmış homomorfizmasıyla, düşey eksene göre yansıma. Sağda: $f(s) = 2$ ile, başka bir eksene göre yansıma. $120$ derecelik $r$ dönmesi birinci ekseni ikincisine götürür ve bir tümleyeni ötekine eşler.
:::

## İki okuma daha

*Otomorfizmalar.* $E$, $A$'nın değişmeli bir normal alt grubu olduğu ve $E/A = G$ olan herhangi bir grup olsun. $\pi\colon E \to G$ izdüşüm olsun. $f$ çaprazlanmış bir homomorfizmaysa $x \mapsto f(\pi(x))x$, $E$'nin $A$ üzerinde ve $G$ üzerinde birim olan bir otomorfizmasıdır. $E$'nin bu iki özelliği taşıyan her otomorfizması bu biçimdedir ve esas $f$'ler $A$'nın elemanlarıyla eşlemeleri verir. Demek ki $H^1(G, A)$, bu otomorfizmaların grubunun $A$ ile eşlemelere göre bölüm grubudur (@exr:grco-automorphisms).

*Sabit noktalar.* Bir $f$ çaprazlanmış homomorfizması, $G$'nin $A$ kümesi üzerinde, şu afin dönüşümlerle bir etkisini tanımlar:
$$ g \ast x = gx + f(g) , $$ {#eq:grco-affine}
çünkü $g \ast (h \ast x) = ghx + gf(h) + f(g) = gh \ast x$'tir. Bir $x$ noktası ancak ve ancak bütün $g$ için $f(g) = x - gx$ ise, yani $f$, $-x$'in esas çaprazlanmış homomorfizması ise sabit kalır. Demek ki $f$'nin $H^1(G, A)$'daki sınıfı ancak ve ancak afin etkinin bir sabit noktası varsa $0$'dır.

Şimdi $G$'nin sonlu olduğunu ve $A$'nın $\mathbb{Q}$ üzerinde bir vektör uzayı olduğunu varsayın. $0$'ın yörüngesinin
$$ x = \frac{1}{\lvert G \rvert} \sum_{h \in G} h \ast 0 = \frac{1}{\lvert G \rvert} \sum_{h \in G} f(h) $$
kütle merkezi sabit kalır, çünkü afin dönüşümler kütle merkezlerini korur. Demek ki $H^1(G, A) = 0$'dır. Grup üzerinden alınan bu ortalama değer her pozitif derecede iş görecektir ve yalnızca $\lvert G \rvert$'nin $A$ üzerinde tersinir olmasını gerektirir (@lem:grco-average).

::: check chk:grco-h1
1. $G$'nin $A$ üzerindeki etkisi aşikâr iken $A$'nın $A \times G$'de kaç tümleyeni vardır? Bunlardan ikisi ne zaman eşleniktir?
2. $C_2$ grubu $A = (\mathbb{Z}/3)^2$'nin iki koordinatının yerlerini değiştirir. $A$'nın $A \rtimes C_2$'de kaç tümleyeni vardır ve kaç sınıf vardır?
3. $\mathbb{Z}$ grubu $\mathbb{R}$ üzerinde $n \ast x = x + n$ ile etki eder. Bu, $H^1(\mathbb{Z}, \mathbb{R})$'de hangi sınıftır ve neden $0$ değildir?
:::

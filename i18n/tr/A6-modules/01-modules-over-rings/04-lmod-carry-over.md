---
title: A4'ten ne taşınır
source: content/A6-modules/01-modules-over-rings/04-lmod-carry-over.md
source_hash: "ab50fa76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A4, değişmeli bir halka üzerinde alt modülleri, bölüm modüllerini, homomorfizmaları ve direkt toplamları kurdu. Oradaki ispatların çoğu $rs = sr$ eşitliğini hiç kullanmadı. Bu kısım o ispatları gözden geçirir ve değişmeliliğin kullanıldığı iki yeri işaretler.

## Değişmeyen kurulumlar

Bundan sonra, aksi söylenmedikçe modül sol modül demektir. A4, Bölüm 8'deki tanımlar, herhangi bir halka üzerindeki sol modüllere sözcükleri değişmeden uygulanır.

- $M$'nin bir [[submodule|alt modülü]], her $r \in R$ ve $n \in N$ için $rn \in N$ olan bir $N$ alt grubudur. Alt modül testi (@prop:modh-submodule-test) aynı ispatla geçerlidir. ${}_R R$'nin alt modülleri sol ideallerdir.
- $M/N$ [[quotient-module|bölüm modülü]], $r(m + N) = rm + N$ ile bir modüldür. Bu iyi tanımlıdır, çünkü $N$ etki altında kapalıdır.
- Bir $\varphi : M \to N$ [[module-homomorphism|homomorfizması]], $\varphi(rm) = r\varphi(m)$ olan toplamsal bir dönüşümdür. Çekirdeği ve görüntüsü alt modüldür.
- Üç izomorfizma teoremi (@thm:modh-isomorphism-theorems) ile $M/N$'nin alt modülleri ve $M$'nin $N$'yi içeren alt modülleri arasındaki karşılık, kelimesi kelimesine geçerlidir.
- $M \oplus N$ [[module-direct-sum|direkt toplamı]] için $r(m, n) = (rm, rn)$ olur. İç direkt toplam (@prop:modh-internal) ve toplam terimlerinin izdüşümlerle test edilmesi (@prop:modh-summand) de geçerlidir.
- Bir sağ modül ya da bir çift modül için aynı sözler, çarpımlar öbür yana yazılarak geçerlidir.

Bir $S$ alt kümesinin gerdiği alt modül, $r_i \in R$ ve $s_i \in S$ olmak üzere $r_1 s_1 + \dots + r_k s_k$ sonlu toplamlarının kümesidir. Yana dikkat edin: katsayılar soldadır. $S = \{m\}$ için devirli alt modül $Rm$ elde edilir. $r \mapsto rm$, ${}_R R$'den ona doğru, çekirdeği $\operatorname{Ann}(m) = \{r : rm = 0\}$ sol ideali olan örten bir homomorfizmadır. Yani A4'teki gibi $Rm \cong R/\operatorname{Ann}(m)$ olur.

$M$ sonlu olduğunda ve halka, $M$ üzerinde etki eden birkaç üreteçle verildiğinde, germe, bir kümeyi toplamlar ve üreteçler altında kapatarak hesaplanabilir. Bunu sırayla her eleman için yapmak bütün alt modülleri listeler.

::: algorithm alg:lmod-submodules (Sonlu bir modülün alt modülleri) {lean="none: this library has only one step of the algorithm"}
Girdi: sonlu bir $M$ değişmeli grubu ve $M$'nin, halkanın etkisini üreten $g_1, \dots, g_s$ dönüşümleri. Çıktı: $M$'nin alt modüllerinin listesi.

1. Listeye sıfır alt modülle başlayın.
2. Listedeki her $N$ alt modülü ve her $m \notin N$ elemanı için $N \cup \{m\}$ kümesinin germesini hesaplayın: yeni bir şey çıkmayana kadar iki elemanın toplamlarını ve $g_i(n)$ görüntülerini eklemeyi tekrarlayın.
3. Germe yeniyse listeye ekleyin. Bir tur hiçbir şey eklemeyince durun.
:::

`Submodules` fonksiyonu, o ana kadar bulunan alt modüllerin bir kuyruğunu ve her birinden elemanlarına giden bir `found` eşlemesini tutar:

```go file=examples/A6/modules/modules.go region=submodules
for len(queue) > 0 {
    s := queue[0]
    queue = queue[1:]
    in := make([]bool, m.size)
    for _, x := range s {
        in[x] = true
    }
    for x := 0; x < m.size; x++ {
        if in[x] {
            continue
        }
        t := m.Span(append(append([]int(nil), s...), x))
        if k := key(t); found[k] == nil {
            found[k] = t
            queue = append(queue, t)
        }
    }
}
```

Her alt modüle ulaşılır, çünkü her alt modül kendi elemanlarının birer birer eklenmesiyle gerilir. Paketin testleri $\mathbb{Z}/12$ için $6$, $\mathbb{Z}/4 \oplus \mathbb{Z}/2$ için $8$, etkisiz $\mathbb{F}_2^2$ için $5$ alt modül bulur. $M_2(\mathbb{F}_2)$ üzerinde bir modül olarak $\mathbb{F}_2^2$ için $2$ alt modül bulur, çünkü tüm matrisler altında yalnızca $0$ ve bütün uzay kapalıdır.

## Birinci değişiklik: homomorfizmalar yalnızca bir gruptur

A4'te @prop:modh-hom-module, $(r\varphi)(m) = r\varphi(m)$ ile $\operatorname{Hom}_R(M, N)$'yi bir $R$-modül yaptı. Değişmeli olmayan bir halka üzerinde bu dönüşüm bir homomorfizma değildir:
$$
(r\varphi)(sm) = rs\,\varphi(m), \qquad s\,(r\varphi)(m) = sr\,\varphi(m),
$$
ve $rs \neq sr$ olduğunda bunlar farklıdır. İki homomorfizmanın toplamı yine bir homomorfizmadır, bu yüzden $\operatorname{Hom}_R(M, N)$ bir değişmeli gruptur. Genel olarak bundan fazlası değildir.

Bir çift modül yapının bir kısmını geri verir. $M$ bir $(R, S)$-çift modülü ise $\operatorname{Hom}_R(M, N)$, $(s\varphi)(m) = \varphi(ms)$ ile bir sol $S$-modüldür. Kontrol kısadır:
$$
(s\varphi)(rm) = \varphi(rms) = r\varphi(ms) = r(s\varphi)(m),
$$
ve $((st)\varphi)(m) = \varphi(mst) = (t\varphi)(ms) = (s(t\varphi))(m)$. Yan değişir: $M$ üzerindeki sağ etki, $M$'den çıkan dönüşümler üzerinde sol etki verir. Aynı biçimde $N$ bir $(R, T)$-çift modülü ise $\operatorname{Hom}_R(M, N)$, $(\varphi t)(m) = \varphi(m)t$ ile bir sağ $T$-modüldür.

Örneğin @prop:modh-hom-from-r içindeki $\operatorname{Hom}_R(R, N) \to N$, $\varphi \mapsto \varphi(1)$ izomorfizması her halka üzerinde geçerlidir. $R$ dönüşümler üzerinde $(s\varphi)(r) = \varphi(rs)$ ile etki ediyorsa bu, sol $R$-modüllerin bir izomorfizmasıdır.

## İkinci değişiklik: r ile çarpma bir homomorfizma değildir

Değişmeli bir halka üzerinde her $r$, bir $\mu_r : M \to M$, $m \mapsto rm$ homomorfizması verir. A4 bunu sık kullandı, örneğin burulma alt modülünü ve $M/rM$ modülünü tanımlamak için. Herhangi bir halka üzerinde ise şu eşitlikler geçerlidir:
$$
\mu_r(sm) = rsm \quad\text{ve}\quad s\mu_r(m) = srm,
$$
dolayısıyla $\mu_r$, $r$, $R$'nin bütün elemanlarıyla değişmeli olduğunda, yani $r$, $Z(R)$ merkezinde olduğunda bir sol $R$-modül homomorfizmasıdır. Merkez dışındaki $r$ için $rM$ bir alt modül olmak zorunda değildir.

::: example ex:lmod-rm (Alt modül olmayan bir rM kümesi)
$R = M_2(k)$, $M = R$ ve $r = e_{11} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ olsun. O zaman $rM$, ikinci satırı $0$ olan matrislerin kümesidir. Soldan çarpma altında kapalı değildir, çünkü $\begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} e_{11} = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$. Bu küme, @sec:lmod-right içindeki gibi bir sağ idealdir. $Mr$ kümesi ikinci sütunu $0$ olan matrislerin kümesidir ve bir sol idealdir.
:::

Çare, ideallerle çalışmaktır. İki yanlı bir $I$ ideali için, $a_i \in I$ olmak üzere $\sum a_i m_i$ sonlu toplamlarının $IM$ kümesi bir alt modüldür, çünkü $r a_i \in I$. O zaman $M/IM$, $R/I$ halkası üzerinde bir modüldür. Nakayama lemması Bölüm 12'de bu biçimde ortaya çıkar.

::: check chk:lmod-carry-over
1. $R = T_2(k)$ halkası $k^2$ sütunları üzerinde etki etsin. $\operatorname{Ann}(e_1)$ ve $\operatorname{Ann}(e_2)$ kümelerini bulun.
2. $M$ bir sol $M_2(k)$-modül olsun. $\operatorname{Hom}_{M_2(k)}(M, M)$, $(r\varphi)(m) = r\varphi(m)$ ile $M_2(k)$ üzerinde bir modül müdür?
3. $\mathbb{H}$ sol $\mathbb{H}$-modülü için hangi $r \in \mathbb{H}$ elemanları $m \mapsto rm$ homomorfizmasını verir?
:::

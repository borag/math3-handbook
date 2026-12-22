---
title: İki teorem, tek ispat
source: content/A4-rings/10-canonical-forms/07-canf-dictionary.md
source_hash: "bbf7a3de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A3, sonlu üreteçli değişmeli gruplar için yapı teoremini ispatladı (@thm:fab-structure) ve A2, rasyonel biçimi ile Jordan biçimini ispatladı. Bölüm 9, her esas ideal bölgesi üzerinde tek bir teoremi ispatladı. $\mathbb{Z}$ üzerinde bu teorem A3'ün teoremidir. $F[x]$ üzerinde, $V_T$'ye uygulandığında, A2'nin teoremidir. Bu yüzden bir taraftaki her kavramın öbür tarafta bir karşılığı vardır.

| Değişmeli gruplar, $\mathbb{Z}$ üzerinde | Operatörler, $F[x]$ üzerinde |
| --- | --- |
| bir $n > 0$ tam sayısı | bir monik polinom $f$ |
| bir $p$ asalı | bir monik indirgenemez polinom $q$ |
| sonlu bir değişmeli grup $G$ | bir operatörün $V_T$ modülü |
| $\mathbb{Z}/n$ devirli grubu | $F[x]/(f)$; $x$, $C(f)$ eşlik matrisiyle etki eder |
| $\lvert G \rvert$ mertebesi | $\chi_T$ karakteristik polinomu |
| $G$'nin üssü | $m_T$ minimal polinomu |
| bir elemanın mertebesi | bir vektörün $m_{T,v}$ minimal polinomu |
| $G$ devirlidir: üs, mertebeye eşittir | $T$ devirlidir: $m_T = \chi_T$ |
| $G$'nin $p$-kısmı | büyük $k$ için $\ker q(T)^k$ primer bileşeni |
| $\mathbb{Z}/p^k$ | $C(q^k)$, ya da $q = x - \lambda$ ise $J_k(\lambda)$ |
| $G$'nin değişmez çarpanları | $T$'nin benzerlik değişmezleri |
| $G$'nin elemanter bölenleri | $T$'nin elemanter bölenleri |
| $p^n$ mertebeli gruplar | $q = x$ olan nilpotent $n \times n$ matrisler |

Satırların her biri tek bir ispattan gelir. $G = \bigoplus \mathbb{Z}/(d_i)$ grubunun mertebesi $d_1 \cdots d_t$'dir ve @thm:canf-cayley-hamilton gereğince $\chi_T = d_1 \cdots d_s$'dir. $G$'nin üssü $d_t$'dir (@prop:fab-exponent-element) ve $m_T = d_s$'dir. İki ifade de @prop:snf-annihilator ile elde edilir. A2'nin primer bileşenleri (@thm:minp-primary-decomposition) $p$-kısımlarıdır, çünkü ikisi de @prop:snf-crt-split içinde bir indirgenemez elemana karşılık gelen toplam terimidir. @fig:canf-dictionary içindeki resim iki sütunu yan yana koyar.

::: figure fig:canf-dictionary {fig=a4-canf-dictionary width=0.95}
Sonlu değişmeli gruplarla operatörler arasındaki sözlük. Solda: $\mathbb{Z}$ için kavramlar. Sağda: bunların $F[x]$ için karşılıkları. Ortadaki sütun, satırın iki tarafını da ispatlayan, Bölüm 9'daki sonucun adını verir.
:::

Son satır bir sayım verir. $p^n$ mertebeli bir değişmeli grup, $e_1 \geq e_2 \geq \dots$ ve $\sum e_i = n$ olan $\mathbb{Z}/p^{e_i}$ gruplarının direkt toplamıdır. Nilpotent bir $n \times n$ matris için $\chi = x^n$ olur ve elemanter bölenleri, $\sum e_i = n$ olan $x^{e_i}$ kuvvetleridir. Her iki tarafta da sınıflar, $n$'nin bölüntülerine karşılık gelir.

::: example ex:canf-dictionary (p'nin dördüncü kuvveti, boyut dört)
$4$'ün bölüntüleri $4$, $3 + 1$, $2 + 2$, $2 + 1 + 1$ ve $1 + 1 + 1 + 1$'dir. Yani izomorfizma farkıyla $p^4$ mertebeli $5$ değişmeli grup vardır (@prop:fab-count-p-power):
$$ \mathbb{Z}/p^4, \quad \mathbb{Z}/p^3 \oplus \mathbb{Z}/p, \quad \mathbb{Z}/p^2 \oplus \mathbb{Z}/p^2, \quad \mathbb{Z}/p^2 \oplus (\mathbb{Z}/p)^2, \quad (\mathbb{Z}/p)^4 . $$
Her cisim üzerinde, benzerlik farkıyla $5$ nilpotent $4 \times 4$ matris vardır:
$$ J_4(0), \quad J_3(0) \oplus J_1(0), \quad J_2(0) \oplus J_2(0), \quad J_2(0) \oplus J_1(0)^{\oplus 2}, \quad 0 . $$
$2 + 2$ bölüntüsü $\mathbb{Z}/p^2 \oplus \mathbb{Z}/p^2$ grubunu ve @ex:canf-similar-pair içindeki $N_1$ matrisini verir. $2 + 1 + 1$ bölüntüsü $N_2$'yi verir. Gruptaki $p$ ile sıfırlanan elemanların sayısı, $p^{\,\text{parça sayısı}}$, matrisin çekirdeğinin boyutuyla, yani parça sayısıyla uyuşur.
:::

Sözlüğün sınırları vardır. $\mathbb{Z}/p$ halkası $p$ elemanlı bir cisimdir ama $F[x]/(q)$, $F$ üzerinde boyutu $\deg q$ olan bir cisimdir ve $F$ sonsuzsa o da sonsuzdur. Yani bir grubun mertebesi bir sayıdır, karşılığı ise derecesi bir boyut olan bir polinomdur. $\mathbb{Z}$'nin tersinir elemanları $\pm 1$'dir, $F[x]$'in tersinir elemanları ise sıfırdan farklı bütün sabitlerdir. Her biri bir seçimin nedenidir: bir tarafta pozitif üreteçler, öbür tarafta monik olanlar.

::: pitfall
Sözlük modülleri eşleştirir; modüllerin elemanlarını tek tek eşleştirmez. $\mathbb{Z}/4$ grubunun $4$ elemanı vardır, $F = \mathbb{Q}$ için karşılığı $F[x]/(x^2)$'nin ise sonsuz çok elemanı vardır. Karşılık gelen şey, alt modüllerin örüntüsü ve yapı teoreminin değişmezleridir.
:::

::: check chk:canf-dictionary
1. $p = 2$ ve $q = x$ için $\mathbb{Z}/2 \oplus \mathbb{Z}/4$ grubuna hangi operatör karşılık gelir?
2. “Sonlu bir değişmeli grubun, mertebesi üsse eşit olan bir elemanı vardır” gerçeğini operatörlerin diline çevirin.
3. $p^3$ mertebeli kaç değişmeli grup vardır ve benzerlik farkıyla kaç nilpotent $3 \times 3$ matris vardır?
:::

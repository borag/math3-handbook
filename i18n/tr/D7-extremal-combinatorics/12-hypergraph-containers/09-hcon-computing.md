---
title: Hesaplama
source: content/D7-extremal-combinatorics/12-hypergraph-containers/09-hcon-computing.md
source_hash: "c03bbb2c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir çizge için parmak izleri

Kleitman ve Winston'ın algoritması kısadır. Program, bir köşe kümesini bir makine kelimesinin bitleri olarak saklar. `g[v]` kelimesi `v`'nin komşularını tutar, `in` bağımsız kümedir, `a` ise açık köşelerin kümesidir.

```go file=examples/D7/containers/containers.go region=split
a = 1<<len(g) - 1 // all vertices are open
for bits.OnesCount32(a) > r {
    best, most := -1, -1
    for v := range g { // the first open vertex with the most open neighbors
        if d := bits.OnesCount32(g[v] & a); a>>v&1 == 1 && d > most {
            best, most = v, d
        }
    }
    a &^= 1 << best
    if in>>best&1 == 1 {
        s |= 1 << best
        a &^= g[best]
    }
}
```

`d > most` testi kesin bir eşitsizliktir, bu yüzden en büyük dereceli ilk köşe alınır. Paketin testleri, @lem:hcon-graph-container içindeki ilk iki maddeyi altı köşeli $32\,768$ çizgenin hepsi için, $R = 0, \dots, 5$ limitleri için ve bütün bağımsız kümeler için kontrol eder. Parmak izi aynı olan iki kümenin geri kalanı da her zaman aynı çıktı.

$R$ limiti listeyi nasıl değiştirir? $C_{20}$ döngüsünün $15\,127$ bağımsız kümesi vardır. Tablo, bazı limitler için parmak izlerini sayar.

| $R$ | parmak izi sayısı | en büyük parmak izi | en büyük kapsayıcı |
| --- | --- | --- | --- |
| 14 | 13 | 2 | 16 |
| 10 | 60 | 4 | 13 |
| 6 | 308 | 5 | 10 |
| 4 | 978 | 6 | 10 |

Daha küçük bir limitle daha fazla parmak izi olur ve kapsayıcılar daha küçüktür. Her satırda farklı parmak izlerinin kapsayıcıları da farklıdır. $R = 10$ için, en çok 13 köşeli 60 kapsayıcı $15\,127$ kümenin hepsini içerir. $R = 6$'dan $R = 4$'e geçerken kapsayıcı sayısı üç katına çıkar, en büyük kapsayıcı ise aynı kalır. Demek ki daha küçük bir limit her zaman yararlı değildir.

## Sayma

@sec:hcon-opening kısmındaki üçgensiz çizge ve iki parçalı çizge sayıları, bütün çizgeler üzerinde dönen bir döngüden gelir. $n = 7$ için bunlardan $2^{21}$ tane vardır. Toplamsız kümeler için bir arama daha iyidir. Arama, $1, 2, \dots, n$ sayıları hakkında bu sırayla karar verir ve iki elemanın bütün toplamlarının kümesini tutar.

```go file=examples/D7/containers/containers.go region=sumfree
count := 0
var try func(z int, set, sums uint64)
try = func(z int, set, sums uint64) { // bit x of set: x is a member; bit x of sums: x is a sum of two members
    if z > n {
        count++
        return
    }
    try(z+1, set, sums) // the sets without z
    if sums>>z&1 == 0 {
        with := set | 1<<z
        try(z+1, with, sums|with<<z) // the sets with z
    }
}
try(1, 0, 0)
```

`with<<z` kaydırması her $x$ elemanını $x + z$'ye, $z$'nin kendisini de $2z$'ye taşır. $z$'ye ulaştığımızda, $z$'ye eşit olabilecek bütün toplamlar yapılmıştır, çünkü bunların terimleri $z$'den küçüktür. Böylece her toplamsız küme tam olarak bir kez sayılır. Program $n = 3$ için $6$, $n = 10$ için $151$ ve $n = 20$ için $9583$ verir (@exr:hcon-count-sum-free).

## Daha sonraki biçimler ve başka ispatlar

Bu bölümün lemmasının birçok biçimi vardır. Balogh, Morris ve Samotij'in makalesi [@baloghmorris2015] ile Saxton ve Thomason'ın makalesinde [@saxtonthomason2015] farklı algoritmalar ve farklı koşullar bulunur. @eq:hcon-condition koşulu derleme makalesinden [@baloghmorris2018] gelir ve bu biçimdeki tam bir ispat Morris, Samotij ve Saxton'ın çalışmasındadır [@morrissamotij2024]. Onlar iki tür köşe için daha genel bir lemma ispatlar ve bunu *üretilmiş* 4-döngü içermeyen çizgeler için kullanır. A. Bernshteyn, M. Delcourt, H. Towsner ve A. Tserunyan, algoritma kullanmayan kısa bir ispat buldu [@bernshteyn2019].

$\delta = 2^{-k(k+1)}$ sabiti, $k$ sayısı $n$ ile birlikte büyüyorsa önem taşır. M. Campos ve W. Samotij, kapsayıcı sayısının $k$'ye daha iyi bir biçimde bağlı olduğu iki kapsayıcı lemmasını kısa ispatlarla ispatladı [@campossamotij2026]. 4 Aralık 2026'da M. Campos ve X. Cheng, parametrelere bağımlılığı logaritmik olan bir kapsayıcı lemması içeren “Containers meets Park-Pham” adlı metni yayımladı [@camposcheng2026]. Bu bir iddiadır ve bu bölüm yazıldığında hakem denetiminden geçmemişti. Başlık, J. Park ve H. T. Pham'ın eşikler üzerine teoreminin (@thm:kkc-park-pham) yazarlarını anar.

::: check chk:hcon-computing
1. Toplamsız kümeler için verilen kodda, $\{1, 2\}$ kümesinin sayılmadığını nasıl görürüz?
2. Tablo, $C_{20}$ ve $R = 10$ için en büyük parmak izinin 4 köşesi olduğunu söylüyor. Açık kısımdaki en büyük derece 2 olduğu sürece, bir “evet” cevabının en az 3 köşe çıkardığını gösterin.
3. $C_{20}$'nin biricik parmak izinin $\emptyset$ olduğu en küçük $R$ kaçtır?
:::

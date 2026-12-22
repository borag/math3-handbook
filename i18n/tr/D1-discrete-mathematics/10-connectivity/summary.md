---
title: Özet
source: content/D1-discrete-mathematics/10-connectivity/summary.md
source_hash: "6d74d431"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Yürüyüş, ayrıtları köşeden köşeye izler. Patika hiçbir ayrıtı yinelemez, yol hiçbir köşeyi yinelemez, döngü ise yalnızca ilk köşesini yineleyen, uzunluğu en az 3 olan kapalı bir yürüyüştür (@def:walk, @def:trail, @def:path, @def:cycle). $u$'dan $v$'ye giden her yürüyüş, $u$'dan $v$'ye giden bir yol içerir (@prop:walk-contains-path).
- Erişilebilirlik bir denklik bağıntısıdır ve sınıfları çizgenin bileşenleridir (@def:connected, @def:connected-component). $n$ köşeli ve $m$ ayrıtlı bir çizgenin en az $n - m$ bileşeni vardır.
- $d(u, v)$ uzaklığı, en kısa bir yolun uzunluğudur (@def:graph-distance). Genişlik öncelikli arama bir kuyruk kullanır ve bir köşeden bütün uzaklıkları $n + m$ ile orantılı sürede bulur (@alg:bfs, @thm:bfs-distance).
- Derinlik öncelikli arama, geri dönmeden önce bir güzergâhı gidebildiği kadar izler (@alg:dfs). Ağacında olmayan her ayrıt bir köşeyi bir atasına bağlar ve bu özellik köprüleri bulur (@def:bridge).
- Bağlantılı bir çoklu çizgenin ancak ve ancak bütün dereceleri çift sayıysa Euler devresi, ancak ve ancak en çok iki derecesi tek sayıysa Euler patikası vardır (@thm:euler-trail). Hierholzer algoritması kapalı patikaları tek bir devre olacak biçimde birleştirir (@alg:hierholzer).
- Hamilton döngüsü her köşeyi bir kez ziyaret eder (@def:hamiltonian-cycle). Hızlı bir sınama bilinmiyor. $n \ge 3$ köşeli ve bütün dereceleri en az $n/2$ olan bir çizge Hamilton çizgesidir (@thm:dirac).
- Bir çizge ancak ve ancak uzunluğu tek sayı olan döngüsü yoksa iki parçalıdır (@thm:bipartite-odd-cycle). Genişlik öncelikli arama iki tarafı ya da uzunluğu tek sayı olan bir döngü bulur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $d(u, v)$ | bir çizgenin iki köşesi arasındaki uzaklık, en kısa bir yolun uzunluğu | @sec:breadth-first-search |

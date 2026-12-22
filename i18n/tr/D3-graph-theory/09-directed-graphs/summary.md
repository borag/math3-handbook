---
title: Özet
source: content/D3-graph-theory/09-directed-graphs/summary.md
source_hash: "dd4857c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Yönlü döngüsü olmayan bir yönlü çizgeye döngüsüz denir; bir yönlü çizge ancak ve ancak bir topolojik sırası varsa döngüsüzdür. Kahn algoritması kaynakları birer birer siler.
- Güçlü bileşenler köşeleri parçalara ayırır ve yoğunlaştırma döngüsüzdür. Tarjan algoritması bileşenleri tek bir derinlik öncelikli aramayla bulur.
- Robbins: en az iki köşesi olan bir çizgenin ancak ve ancak 2-ayrıt-bağlantılı ise güçlü bir yönlendirmesi vardır.
- Turnuva, $K_n$ çizgesinin bir yönlendirmesidir. Bir turnuvanın geçişli olması, döngüsüz olması ve puanlarının $0, 1, \dots, n - 1$ olması birbirine denktir.
- Rédei: her turnuvanın bir Hamilton yolu vardır ve ikili ekleme yaklaşık $n \log_2 n$ oyunla bir tane bulur. Camion: en az üç köşeli bir turnuvanın ancak ve ancak güçlü ise bir Hamilton döngüsü vardır. Moon: güçlü bir turnuvada her köşe, 3'ten $n$'ye kadar her uzunlukta bir döngü üzerindedir.
- Landau: puanı en büyük olan köşe bir kraldır. $s_1 \le \dots \le s_n$ tam sayıları ancak ve ancak her $k$ için $s_1 + \dots + s_k \ge \binom{k}{2}$ ise ve $k = n$ için eşitlik varsa bir puan dizisidir.
- Gallai-Roy: $G$'nin her $D$ yönlendirmesi için $\ell(D) \ge \chi(G) - 1$ olur ve bir yönlendirmede eşitlik sağlanır. Döngüsüz yönlendirmeler için $a(G) = a(G - e) + a(G / e)$ özyinelemesi Stanley teoremini ispatlar.
- Altta yatan çizgesi bağlantılı olan bir yönlü çizgenin ancak ve ancak her köşede $\deg^{+}(v) = \deg^{-}(v)$ ise bir Euler devresi vardır. $B(k, n)$ çizgesinin bir Euler devresi bir de Bruijn dizisi verir.
- Yönlü döngüsüz bir çizgenin tek bir çekirdeği vardır ve Richardson varlığı uzunluğu tek sayı olan yönlü döngüsü olmayan çizgelere genişletir. Chvátal-Lovász: her yönlü çizgenin bir yarı çekirdeği vardır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\deg^{+}(v)$ | $v$'nin çıkış derecesi | @sec:dig-basics |
| $\deg^{-}(v)$ | $v$'nin giriş derecesi | @sec:dig-basics |
| $s(v)$ | $v$'nin bir turnuvadaki puanı | @sec:dig-tournaments |
| $\ell(D)$ | $D$'nin bir yönlü yolunun yay sayısıyla en büyük uzunluğu | @sec:dig-gallai-roy |
| $B(k, n)$ | de Bruijn çizgesi | @sec:dig-de-bruijn |

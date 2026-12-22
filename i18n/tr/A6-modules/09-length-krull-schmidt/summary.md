---
title: Özet
source: content/A6-modules/09-length-krull-schmidt/summary.md
source_hash: "fa0df997"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir modülün alt modüllerinin her azalan zinciri durduğunda modüle Artin modülü denir (@def:flen-artinian-module). $\mathbb{Z}$ Noether modülüdür ama Artin modülü değildir, $\mathbb{Z}(p^\infty)$ ise Artin modülüdür ama Noether modülü değildir (@prop:flen-prufer). İki koşul da alt modüllere, bölüm modüllerine ve genişlemelere geçer (@prop:flen-extension).
- Bir halka yalnızca bir yanda Noether olabilir (@prop:flen-left-not-right). Bir cisim üzerinde sonlu boyutlu cebirler ve bir bölme halkası üzerinde $M_n(D)$, her iki yanda da Noether ve Artin'dir.
- Bir modülün herhangi iki bileşim serisi denktir (@thm:flen-jordan-holder). Bir modül ancak ve ancak Noether ve Artin ise sonlu uzunluklu olur (@thm:flen-finite-length).
- Uzunluk, kısa tam dizilerde toplamsaldır (@thm:flen-length-additive). Bir esas ideal bölgesi üzerinde $a \neq 0$ için $\ell(R/(a))$, $a$'nın asal çarpanlarının katlılıkla sayılmış sayısıdır (@prop:flen-zn-length). Bir bölme halkası üzerinde $\ell(D^n) = n$ olur (@prop:flen-vector-space). @alg:flen-length, sonlu bir değişmeli grubun uzunluğunu hesaplar.
- Sonlu uzunluklu bir modülün bir endomorfizması $f$ için, yeterince büyük $n$ değerlerinde $M = \ker f^n \oplus f^n(M)$ olur (@thm:flen-fitting). @alg:flen-fitting, bir matrisin bu ayrışımını rankları kullanarak bulur. Sonlu uzunluklu ayrışmaz bir modülde her endomorfizma nilpotent ya da tersinirdir (@cor:flen-nilpotent-or-unit).
- Bir halkada tersinir olmayan elemanların kümesi toplama altında kapalıysa halkaya yerel halka denir (@def:flen-local-ring). Bu durumda tersinir olmayan elemanlar tek maksimal sol ideali oluşturur (@prop:flen-local-ideal). Sonlu uzunluklu bir modül ancak ve ancak endomorfizma halkası yerel ise ayrışmazdır (@thm:flen-local-endomorphisms).
- Sonlu uzunluklu bir modül, ayrışmaz modüllerin direkt toplamıdır ve bu ayrışım, sıralama ve izomorfizma farkıyla tektir (@thm:flen-krull-schmidt). $k[x]$ üzerinde toplam terimleri $k[x]/(p^e)$ biçimindedir (@prop:flen-kx-indecomposable). Bu, Jordan biçiminin tekliğini verir. Sonlu uzunluk olmadan ayrışım tek olmak zorunda değildir: $\mathbb{Z}[\sqrt{-5}]$ üzerinde $I \oplus J \cong R \oplus R$ olur (@prop:flen-ks-fails).

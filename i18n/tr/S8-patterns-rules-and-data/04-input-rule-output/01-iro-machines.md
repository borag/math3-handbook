---
title: Sayı makineleri
source: content/S8-patterns-rules-and-data/04-input-rule-output/01-iro-machines.md
source_hash: "7e4a692c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sayı makinesinin üzerinde bir kural yazılıdır. Makineye bir sayı koyarsınız, makine kuralını uygular ve bir sayı çıkar. Giren sayıya girdi, çıkan sayıya çıktı denir. @fig:iro-one iki makineyi gösteriyor.

::: figure fig:iro-one {fig=s8-iro-one width=1}
İki sayı makinesi. (a) Kural “4 ile çarpın”: 5 girer, 20 çıkar. (b) Kural “7 ekleyin”: 5 girer, 12 çıkar.
:::

::: example ex:iro-one-step (Tek adım)
“$\times 4$” makinesi 5'i 20'ye, 9'u 36'ya, 0'ı 0'a dönüştürür. “$+ 7$” makinesi 5'i 12'ye, 9'u 16'ya, 0'ı 7'ye dönüştürür.
:::

Bir makinenin iki adımı olabilir. İlk adımın çıktısı doğrudan ikinci adıma girer. @fig:iro-two (a) içindeki makinede ilk adım 2 ile çarpar, ikinci adım 1 ekler. Girdi 3 ise ilk adım 6 verir, ikinci adım 7 verir.

::: figure fig:iro-two {fig=s8-iro-two width=1}
Aynı iki adımı farklı sırada yapan iki makine. (a) 2 ile çarpın, sonra 1 ekleyin: 3, 7 verir. (b) 1 ekleyin, sonra 2 ile çarpın: 3, 8 verir.
:::

::: example ex:iro-rule-letter (Bir makine ve harfli bir kural)
“$\times 2$, sonra $+ 1$” makinesi, Bölüm 3'teki $2n + 1$ kuralıyla aynı işi yapar. Girdi $n$ ise ilk adım $2n$ verir, ikinci adım $2n + 1$ verir.
:::

::: pitfall pit:iro-order (Adımların sırası)
@fig:iro-two içindeki iki makinenin adımları aynıdır ama sıraları farklıdır ve farklı çıktılar verirler: 7 ve 8. Adımları her zaman makinenin sırasıyla, soldan sağa yapın.
:::

::: example ex:iro-every-input (Her girdi için bir çıktı)
Bir makine aynı girdi için her zaman aynı çıktıyı verir. @fig:iro-two (a) içindeki makineye bugün 3 koyar, yarın yine 3 koyarsanız iki seferde de 7 elde edersiniz.
:::

::: check chk:iro-machines
1. Kural “$\times 6$”. 4, 7 ve 10 için ne çıkar?
2. Kural “$- 3$, sonra $\times 5$”. 10 için ne çıkar?
3. Kural “$\times 5$, sonra $- 3$”. 10 için ne çıkar? 2. sorudakiyle aynı mı?
:::

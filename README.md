# JVM GC Benchmark — G1GC vs ZGC

Pequeno projeto para **estressar alocações** na JVM, gerar **logs de GC** e comparar **G1GC** vs **ZGC** (Java 21+). Inclui um executável simples com parâmetros para controlar o volume de alocações e a pressão na Old Gen, além de instruções para coletar **JFR**.

---

## 📦 Requisitos

* **JDK 21+** (recomendado LTS)
* Terminal (bash, PowerShell ou CMD)

---

## 🗂 Estrutura sugerida

```
.
├─ src/
│  └─ main/
│     └─ java/
│        └─ test/
│           └─ GCTest.java
└─ out/           # (gerado pelo javac)
```

> O arquivo **GCTest.java** usa `package test;`.

---

## 🔧 Compilar

```bash
javac -d out src/main/java/test/GCTest.java
```

---

## ▶️ Executar (comandos prontos)

### G1GC (logs simples)

```bash
java -cp out -Xms512m -Xmx512m -XX:+UseG1GC -Xlog:gc* test.GCTest
```

### G1GC + JFR (grava run.jfr)

```bash
java -cp out \
  -XX:StartFlightRecording=filename=run.jfr,dumponexit=true \
  -Xlog:gc* -XX:+UseG1GC -Xms512m -Xmx512m \
  test.GCTest
```

### ZGC (logs simples)

```bash
java -cp out -Xms512m -Xmx512m -XX:+UseZGC -Xlog:gc* test.GCTest
```

### ZGC + JFR

```bash
java -cp out \
  -XX:StartFlightRecording=filename=run.jfr,dumponexit=true \
  -Xlog:gc*,safepoint -XX:+UseZGC -Xms512m -Xmx512m \
  test.GCTest
```

> Abra o `run.jfr` no **JDK Mission Control** para gráficos de alocação, pausas, etc.

---

## ⚙️ Parâmetros úteis da JVM

* **Alvos de pausa (G1):** `-XX:MaxGCPauseMillis=20`
* **Tamanho das regiões (G1):** `-XX:G1HeapRegionSize=1m|2m|4m|8m|16m|32m`
* **Logs em arquivo:** `-Xlog:gc*:file=g1.log:tags,uptime,time,level`
* **ZGC** (quando ver *Allocation Stall*): aumente o heap: `-Xms1g -Xmx1g`

---

## 🔩 Opções do programa (linha de comando)

Você pode ajustar o padrão de alocação **sem recompilar**.

```
uso: java ... test.GCTest [flags]

Flags:
  -n <long>            Número de iterações do burst de alocação (default: 120_000_000)
  -alloc <int>         Tamanho do array alocado por iteração, em bytes (default: 128)
  -holdCount <int>     Quantidade de arrays mantidos vivos (pressiona Old Gen) (default: 1_000_000)
  -holdSize <int>      Tamanho de cada array mantido vivo, em bytes (default: 256)
  -progress <int>      Intervalo de progresso (iterações) para logar (default: 10_000_000)
  --no-warmup          Desativa aquecimento do JIT (por padrão há um warmup curto)
  --humongous          Aloca alguns arrays "humongous" (>= metade da região) para testar G1 Humongous
  --help               Mostra ajuda
```

Exemplos:

```bash
# Burst mais leve, Old Gen mais pesada
java -cp out -Xms512m -Xmx512m -XX:+UseG1GC -Xlog:gc* \
  test.GCTest -n 80_000_000 -holdCount 1_500_000 -holdSize 256

# Cria objetos humongous (útil para ver comportamento específico do G1)
java -cp out -Xms1g -Xmx1g -XX:+UseG1GC -Xlog:gc* \
  test.GCTest --humongous -n 50_000_000 -alloc 512000
```

---

## 🧪 O que observar nos logs

* **Pausas Young / Evacuation:** `Pause Young (G1 Evacuation Pause)`
* **Promoções:** `Old regions: X->Y` crescendo rápido ⇒ muita sobrevivência
* **Humongous regions:** objetos ≥ 50% do tamanho da região (p.ex., ≥512KB quando `region=1M`)
* **ZGC:** fases *Mark*/*Relocate* majoritariamente concorrentes e pausas muito curtas

Regra prática:

* **G1** (padrão) → excelente equilíbrio throughput/latência
* **ZGC** → latências menores e mais estáveis; combine com heap um pouco maior quando necessário

---

## 🧾 Código (GCTest.java)

```java
package test;

import java.lang.management.GarbageCollectorMXBean;
import java.lang.management.ManagementFactory;
import java.time.Duration;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;

public class GCTest {
    // Defaults
    private static long N = 120_000_000L;     // iterações de burst
    private static int ALLOC_SIZE = 128;      // bytes por iteração
    private static int HOLD_COUNT = 1_000_000; // arrays vivos (Old Gen)
    private static int HOLD_SIZE = 256;       // bytes por array vivo
    private static int PROGRESS_EVERY = 10_000_000;
    private static boolean WARMUP = true;
    private static boolean HUMONGOUS = false;

    // Anti-OTD (optimizing to death): evita eliminação pelo JIT
    private static volatile int BLACKHOLE = 0;

    public static void main(String[] args) {
        if (!parseArgs(args)) return; // help já impresso

        printJvmInfo();

        if (WARMUP) doWarmup();

        Instant t0 = Instant.now();
        runBurstAllocations();
        List<byte[]> hold = holdOldGen();
        Instant t1 = Instant.now();

        long used = usedHeap();
        System.out.printf("\nDone. Time: %s | UsedHeap≈%s MB | Hold=%d x %dB\n",
                Duration.between(t0, t1), used / (1024 * 1024), HOLD_COUNT, HOLD_SIZE);

        // Evita que o 'hold' seja otimizado fora
        BLACKHOLE ^= hold.hashCode();
    }

    private static void runBurstAllocations() {
        if (HUMONGOUS) {
            // Cria alguns objetos humongous (>= 50% da região típica de 1MB)
            for (int i = 0; i < 8; i++) {
                byte[] big = new byte[Math.max(ALLOC_SIZE, 600_000)];
                BLACKHOLE ^= big[0];
            }
        }

        for (long i = 0; i < N; i++) {
            byte[] buf = new byte[ALLOC_SIZE];
            buf[0] = (byte) (i & 0xFF);
            BLACKHOLE ^= buf[0];

            if (PROGRESS_EVERY > 0 && i % PROGRESS_EVERY == 0 && i > 0) {
                System.out.printf("progress: %,d / %,d (used≈%d MB)\n", i, N, usedHeap() / (1024 * 1024));
            }
        }
    }

    private static List<byte[]> holdOldGen() {
        ArrayList<byte[]> hold = new ArrayList<>(HOLD_COUNT);
        for (int i = 0; i < HOLD_COUNT; i++) {
            hold.add(new byte[HOLD_SIZE]);
        }
        return hold;
    }

    private static void doWarmup() {
        // Pequeno warmup para JIT e alocador
        for (int r = 0; r < 3; r++) {
            for (int i = 0; i < 5_000_0; i++) {
                byte[] b = new byte[128];
                BLACKHOLE ^= b[0];
            }
        }
    }

    private static void printJvmInfo() {
        System.out.println("=== JVM Info ===");
        System.out.println("java.version=" + System.getProperty("java.version"));
        System.out.println("java.vendor=" + System.getProperty("java.vendor"));
        System.out.println("os.name=" + System.getProperty("os.name"));
        System.out.println("Available processors=" + Runtime.getRuntime().availableProcessors());
        System.out.println("InitialHeap≈" + Runtime.getRuntime().totalMemory() / (1024 * 1024) + " MB");
        System.out.print("GCs: ");
        for (GarbageCollectorMXBean gc : ManagementFactory.getGarbageCollectorMXBeans()) {
            System.out.print(gc.getName() + " ");
        }
        System.out.println("\n=================\n");
    }

    private static long usedHeap() {
        Runtime rt = Runtime.getRuntime();
        return rt.totalMemory() - rt.freeMemory();
    }

    private static boolean parseArgs(String[] args) {
        for (int i = 0; i < args.length; i++) {
            switch (args[i]) {
                case "--help":
                case "-h":
                    printHelp();
                    return false;
                case "--no-warmup":
                    WARMUP = false; break;
                case "--humongous":
                    HUMONGOUS = true; break;
                case "-n":
                    N = parseLongArg(args, ++i, N, "-n"); break;
                case "-alloc":
                    ALLOC_SIZE = (int) parseLongArg(args, ++i, ALLOC_SIZE, "-alloc"); break;
                case "-holdCount":
                    HOLD_COUNT = (int) parseLongArg(args, ++i, HOLD_COUNT, "-holdCount"); break;
                case "-holdSize":
                    HOLD_SIZE = (int) parseLongArg(args, ++i, HOLD_SIZE, "-holdSize"); break;
                case "-progress":
                    PROGRESS_EVERY = (int) parseLongArg(args, ++i, PROGRESS_EVERY, "-progress"); break;
                default:
                    System.err.println("Arg desconhecido: " + args[i]);
                    printHelp();
                    return false;
            }
        }
        return true;
    }

    private static long parseLongArg(String[] args, int idx, long def, String flag) {
        if (idx >= args.length) {
            throw new IllegalArgumentException("Faltou valor para " + flag);
        }
        String raw = args[idx].replace("_", "");
        return Long.parseLong(raw);
    }

    private static void printHelp() {
        System.out.println("uso: java ... test.GCTest [flags]\n" +
                "  -n <long>        Iterações do burst (default: 120_000_000)\n" +
                "  -alloc <int>     Tamanho do array alocado em cada iteração, bytes (default: 128)\n" +
                "  -holdCount <int> Quantidade de arrays vivos na Old Gen (default: 1_000_000)\n" +
                "  -holdSize <int>  Tamanho de cada array vivo, bytes (default: 256)\n" +
                "  -progress <int>  Intervalo para logar progresso (default: 10_000_000)\n" +
                "  --no-warmup      Desativa warmup do JIT\n" +
                "  --humongous      Aloca objetos humongous para testar comportamento do G1\n" +
                "  --help           Exibe esta ajuda\n");
    }
}
```

---

## 🧰 Dicas rápidas de interpretação

* `Pause Young ... Xms` → latência; compare entre execuções
* `Old regions: A->B` crescendo muito rápido → muitas promoções (talvez `-Xmx` pequeno ou alto churn)
* **Spikes** isolados (ex.: 30 ms) são normais quando a coleção está maior; faça múltiplas execuções e compare **médias**

---


## 🙌 Créditos

Feito para estudos de **JVM Internals**: GC, memória e tuning (Java 21).

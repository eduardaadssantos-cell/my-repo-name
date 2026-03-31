# Meu Projeto CI

# Projeto CI com act

## Validação Parte 3

Saída do comando `act -l`:

Stage  Job ID             Job name
0      teste-basico       teste-basico
0      setup-e-lint       setup-e-lint
1      testes-unitarios   testes-unitarios
1      scan-de-seguranca  scan-de-seguranca
2      build-e-deploy     build-e-deploy


---

## Validação Parte 4

É possível comprovar que o Job 2 (testes-unitarios) e o Job 3 (scan-de-seguranca) rodaram em paralelo porque:

- Ambos aparecem no mesmo Stage (Stage 1) na saída do comando act -l
- Isso indica que não há dependência entre eles
- Durante a execução com o act, os logs aparecem intercalados no terminal
- Cada job roda em um contêiner separado (docker)

Portanto, os dois jobs são executados simultaneamente (em paralelo).

# dio-simulador-ransomware

Laboratório educacional em Python para simular o comportamento básico de um ransomware (criptografia simétrica com `Fernet`, mensagem de resgate e restauração de arquivos) em ambiente controlado, com foco em análise defensiva.

>  **Aviso educacional:** Este projeto foi desenvolvido exclusivamente para fins de estudo e simulação local em ambiente isolado. Não utilize técnicas de criptografia ou captura de dados em sistemas de terceiros.

## Sobre o Laboratório

- **Implementado e testado:** simulação de ransomware (`ransomware.py`), geração de chave simétrica (`chave.key`), criação da nota de resgate (`LEIA ISSO.txt`) e restauração dos arquivos de teste (`descriptografar.py`).
- **Capturas do Processo:** geração de capturas em todo o processo, da execução do ransomware ao ato de descriptografar arquivos com script de python.
  
## Cenários Executados

### 1. Preparação do ambiente de teste
Criação dos arquivos fictícios dentro de `test_files/` antes da simulação:

![dados_confidenciais antes](images/01-dados-confidenciais-antes.PNG)
![senhas.txt antes](images/02-senhas-antes.PNG)

### 2. Execução da simulação de ransomware (`ransomware.py`)
Geração da chave simétrica (`chave.key`), varredura de `test_files/`, criptografia com `Fernet` e criação da nota de resgate `LEIA ISSO.txt`:

![Código do ransomware - parte 1](images/03-ransomware-codigo-parte1.PNG)
![Código do ransomware - parte 2](images/04-ransomware-codigo-parte2.PNG)
![Execução do ransomware no terminal](images/05-ransomware-execucao-terminal.PNG)

### 3. Evidências após a criptografia
Confirmação de que os arquivos perderam o conteúdo legível, a chave foi salva e a mensagem de resgate foi gerada:

![senhas.txt criptografado](images/06-senhas-criptografado.PNG)
![Mensagem de resgate LEIA ISSO.txt](images/07-mensagem-resgate-leia-isso.PNG)
![Chave Fernet gerada](images/08-chave-fernet-gerada.PNG)
![dados_confidenciais criptografado](images/09-dados-confidenciais-criptografado.PNG)

### 4. Restauração e ajustes no script (`descriptografar.py`)
Validação da recuperação dos arquivos usando `chave.key`, incluindo correções pontuais de desenvolvimento (argumento em `encontrar_arquivos`, leitura com `.read()` e indentação):

![Código inicial do descriptografar.py](images/10-descriptografar-codigo-inicial.PNG)
![Revisão de carregar_chave](images/11-descriptografar-revisao-carregar-chave.PNG)
![Execução do descriptografar.py com sucesso](images/12-descriptografar-execucao-sucesso.PNG)
![dados_confidenciais restaurado](images/13-dados-confidenciais-restaurado.PNG)
![senhas.txt restaurado](images/14-senhas-restaurado.PNG)

## Reflexão sobre Defesa

Simular o comportamento de um ransomware em ambiente controlado ajuda a enxergar que a criptografia é apenas a etapa final de um incidente. Em cenários reais, a redução de impacto depende de defesa em profundidade combinando controles técnicos e operacionais:

- **Antivírus e EDR:** soluções modernas com detecção comportamental, heurística e bloqueio de execução não autorizada ajudam a interceptar scripts suspeitos, varreduras em massa de arquivos e tentativas de injeção ou captura de entrada (como hooks associados a keyloggers) antes que a cifragem se complete.
- **Firewall e controle de rede:** regras de segmentação reduzem a movimentação lateral caso uma estação seja comprometida, enquanto políticas de *egress* (saída) limitam conexões externas não previstas — dificultando exfiltração de dados ou comunicação com canais de comando e controle (por exemplo, tráfego SMTP/HTTP anômalo).
- **Sandboxing:** executar anexos, binários ou scripts desconhecidos em ambientes isolados e descartáveis permite observar comportamentos maliciosos com segurança antes de qualquer exposição em máquinas de produção ou estações corporativas.
- **Conscientização do usuário:** treinamentos contínuos contra *phishing*, engenharia social e downloads de origem duvidosa atacam a principal porta de entrada de ameaças, reforçando hábitos como validar remetentes e reportar anomalias rapidamente.

Como complemento indispensável contra ransomware, vale manter backups offline, versionados e imutáveis (seguindo a lógica 3-2-1), princípio do menor privilégio e testes periódicos de restauração.

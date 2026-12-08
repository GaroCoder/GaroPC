# Garo PC

<img src="assets/garo-logo.png" width="96" align="right" alt="Garo PC">

**Deixe o PC leve para jogar: otimiza, limpa e monitora, tudo com desfazer.**
App para Windows 10/11 (x64), em português. Criado por **[GaroCoder](https://github.com/GaroCoder)**.

- **Painel e sensores:** CPU, GPU, RAM, discos e rede ao vivo, temperaturas, clocks e overlay de FPS nos jogos (Ctrl+Shift+O).
- **Ajustes:** dezenas de otimizações para jogos, desempenho, privacidade e interface, cada uma com um (i) explicando o que faz e um botão de desfazer. Os itens arriscados ficam em **Avançado**, com aviso.
- **Ferramentas:** reparos rápidos do Windows (áudio, rede, Windows Update, impressora…), prioridade alta por jogo, troca de DNS, remoção de apps que vêm com o Windows e liberar RAM.
- **Disco:** mostra para onde vai o espaço (com mapa visual) e limpa temporários com prévia e confirmação.
- **Inicialização:** liga e desliga o que abre com o Windows.
- **Verificar arquivo:** analisa com o Microsoft Defender sem executar nada.

## Baixar e instalar

1. Vá em **[Releases](https://github.com/GaroCoder/GaroPC/releases/latest)** e baixe `GaroPC-x.y.z-Setup.exe`.
2. Abra o instalador e escolha se instala para todos os usuários ou só para você. O driver PawnIO (temperatura da CPU) e o PresentMon (FPS) oficiais já vêm junto, na pasta Ferramentas: nada é baixado à parte. O Garo usa o PresentMon direto e só abre o instalador do PawnIO se você clicar em "Instalar PawnIO" (Configurações).
3. O Windows SmartScreen pode avisar, porque o instalador não tem assinatura digital paga: clique em **Mais informações › Executar assim mesmo**.

Prefere sem instalar? Baixe o `GaroPC-x.y.z-portatil.zip`, extraia e abra o `GaroPC.exe`. Não precisa do .NET.

**Atualizações:** ao abrir, o Garo confere se há versão nova aqui no GitHub e pergunta se você quer atualizar. Ele baixa, confere o SHA-256 e instala sozinho. Dá para desligar em Configurações.

## Cuidados

- **Sem telemetria.** A única consulta automática é a de atualização, neste repositório. O VirusTotal só é usado se você ativar, e aí vai só o SHA-256 do arquivo.
- **Sempre abre como administrador**, porque mexe em configurações do Windows. "Iniciar com o Windows" usa a tarefa agendada `GaroPC`.
- **Nada é aplicado sem você confirmar.** Antes de gravar, o Garo guarda o valor anterior, e "Desfazer" volta exatamente a ele. Ajustes em lote criam um ponto de restauração.

## Primeiros passos

1. **Painel:** em até 3 segundos aparecem os números. Compare com o Gerenciador de Tarefas (Ctrl+Shift+Esc).
2. **Verificações:** a página carrega sozinha. Confira, por exemplo, se a RAM e o monitor estão na velocidade esperada.
3. **Ajustes:** os estados ("Aplicado", "Não aplicado", "Parcial") são lidos do registro na hora.
   - Para experimentar, aplique um item simples, como "Mostrar extensões de arquivo". Depois clique em "Desfazer" e confira no Explorer.
4. **Armazenamento › Limpeza › Analisar temporários:** siga Revisar seleção → Confirmar limpeza → Ver resultado.
5. **Histórico:** fica em `%LOCALAPPDATA%\GaroPC\history.jsonl`.

## Atalhos de teclado

- Ctrl+1 a Ctrl+9: troca de página, na ordem da barra lateral (Ctrl+, abre Configurações).
- Ctrl+Shift+O: liga e desliga o overlay de desempenho, mesmo com o jogo em primeiro plano.
- Ctrl+F (em Sensores): busca um sensor.
- Alt + letra sublinhada: aciona o botão correspondente.
- Ctrl+Shift+T: alterna entre tema claro e escuro.
- Tab / Shift+Tab: navegação (o foco tem contorno visível).

## Dados locais

| Caminho | Conteúdo |
|---|---|
| `%LOCALAPPDATA%\GaroPC\history.jsonl` | Histórico (diagnósticos, limpezas, verificações, ajustes, inicialização) |
| `%LOCALAPPDATA%\GaroPC\tweaks-backup.json` | Valor anterior de cada chave alterada pelos Ajustes, usado pelo "Desfazer" |
| `%LOCALAPPDATA%\GaroPC\snapshots.jsonl` | Retratos de Verificações › Comparar antes e depois |
| `%LOCALAPPDATA%\GaroPC\settings.json` | Tema, VirusTotal, bandeja, PresentMon, sensores, alertas, overlay e janela |
| `%LOCALAPPDATA%\GaroPC\logs\` | Logs CSV de sensores, só quando você liga "Gravar log" |
| `%LOCALAPPDATA%\GaroPC\secrets\` | Chave do VirusTotal cifrada com DPAPI |
| `%LOCALAPPDATA%\GaroPC\work\`, `helper\` | Áreas temporárias, limpas ao terminar |

Para remover o app:

1. Clique em **Ajustes › Desfazer tudo**, se quiser voltar os ajustes.
2. Desinstale pelo Windows (Configurações › Apps) ou, na versão portátil, apague a pasta. Os dados ficam em `%LOCALAPPDATA%\GaroPC`.

## Limitações conhecidas

- A verificação local não substitui um antivírus. "Nenhuma ameaça detectada" é o resultado do Defender naquele momento, com as definições atuais.
- ZIP com senha, instaladores MSI e conteúdo acima dos limites (profundidade 3, 5.000 itens, 2 GB) aparecem como **Parcial**.
- Componentes do Windows assinados por catálogo aparecem como "sem assinatura embutida".
- O Windows cria no máximo um ponto de restauração a cada 24 horas. Se já existir um recente, o Garo avisa e segue com ele.
- Temperatura da CPU: exige o Garo como administrador e o driver PawnIO (pawnio.eu). Sem isso o cartão mostra N/D; a zona térmica ACPI aparece na lista, mas não é a temperatura da CPU (num Ryzen a 47 °C ela marcou 16,9 °C). A da GPU funciona sem admin.
- Overlay: aparece sobre jogos em janela ou tela cheia sem bordas; em tela cheia exclusiva o Windows pode escondê-lo. O FPS ao vivo exige admin e o PresentMon oficial.
-

## Licença

Gratuito para usar. © 2026 GaroCoder, todos os direitos reservados: não é permitido copiar, modificar, descompilar ou redistribuir. Veja [LICENSE.txt](LICENSE.txt).

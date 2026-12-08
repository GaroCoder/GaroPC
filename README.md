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

**[⬇️ Baixar a versão mais recente](https://github.com/GaroCoder/GaroPC/releases/latest)**

## Telas

### Painel

![Painel do Garo PC](assets/painel.png)

A primeira tela. Mostra ao vivo:

- **CPU:** uso e temperatura.
- **GPU:** uso, VRAM, temperatura e energia.
- **RAM:** quanto está livre.
- **Disco:** o mais ativo no momento.

Mais abaixo ficam:

- **Diagnosticar meu PC:** lê o sistema e sugere o que melhorar, sem alterar nada.
- **Plano de energia:** troca com um clique.
- O gráfico dos últimos 60 segundos e os programas que mais pesam.

### Sensores

![Sensores do Garo PC](assets/sensores.png)

Todos os sensores do PC numa lista com valor atual, mínimo, máximo e média:

- temperaturas, clocks e energia;
- ventoinhas e tensões;
- uso de cada núcleo.

Clique num sensor para ver o gráfico. Dá para buscar (Ctrl+F), exportar CSV e gravar log. O botão **Overlay no jogo** liga o FPS e as temperaturas por cima do jogo (Ctrl+Shift+O).

> Esta captura foi feita com o Garo sem permissão de administrador, por isso a CPU aparece como **N/D**. No uso normal ele abre como administrador. Com o driver PawnIO instalado (vem junto), a temperatura, o clock e a energia da CPU aparecem aqui e no Painel.

### Ajustes

![Ajustes do Garo PC](assets/ajustes.png)

Mais de 100 otimizações em caixinhas, divididas por categoria: Jogos, Desempenho, Privacidade, Interface e Avançado.

- **Liga e desliga:** cada ajuste tem um interruptor.
- **Botão (i):** explica o que muda e se precisa reiniciar.
- **Seleção rápida:** perfis prontos (Jogos, Notebook, Privacidade) ou só os recomendados (⭐).
- **Segurança:** antes de aplicar, o Garo guarda o valor anterior e pode criar um ponto de restauração. **Desfazer tudo** volta o PC como estava.

## Baixar e instalar

1. Vá em **[Releases](https://github.com/GaroCoder/GaroPC/releases/latest)** e baixe `GaroPC-x.y.z-Setup.exe`.
2. Abra o instalador e escolha se instala para todos os usuários ou só para você.
3. Deixe marcada a opção **"Instalar o driver de sensores PawnIO"**. Sem ela a temperatura da CPU não aparece. É o instalador oficial (assinado) que já vem junto: nada é baixado.
4. O Windows SmartScreen pode avisar, porque o instalador não tem assinatura digital paga: clique em **Mais informações › Executar assim mesmo**.

**Prefere sem instalar?** Baixe o `GaroPC-x.y.z-portatil.zip`, extraia e abra o `GaroPC.exe`. Não precisa do .NET.

- Na versão portátil, o Painel avisa se o PawnIO não estiver instalado. Clique em **Instalar PawnIO** e confirme: ele já está na pasta `Ferramentas`.
- O PresentMon (FPS) também vem junto e é usado direto.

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
- Temperatura da CPU:
  - Exige o Garo como administrador e o driver PawnIO, que vem junto. Sem isso o cartão mostra N/D.
  - A zona térmica ACPI aparece na lista, mas não é a temperatura da CPU. Num Ryzen a 47 °C, ela marcou 16,9 °C.
  - A temperatura da GPU funciona sem admin.
- Overlay:
  - Aparece sobre jogos em janela ou em tela cheia sem bordas. Em tela cheia exclusiva, o Windows pode escondê-lo.
  - O FPS ao vivo exige admin e o PresentMon, que também vem junto.

## Licença

Gratuito para usar. © 2026 GaroCoder, todos os direitos reservados: não é permitido copiar, modificar, descompilar ou redistribuir. Veja [LICENSE.txt](LICENSE.txt).

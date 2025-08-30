<h1>🧩 AutoShare</h1>

<p><strong>AutoShare</strong> é uma ferramenta para jogadores de <strong>Tibia</strong> que automatiza a coleta, processamento e divisão de informações de <strong>Hunt Analyzer</strong> e <strong>Party Hunt</strong> diretamente da área de transferência.</p>

<p>Ele foi desenvolvido para <strong>registrar histórico de hunts</strong> e <strong>calcular divisão de loot automaticamente</strong>, exibindo notificações no tray do Windows.</p>

<hr/>

<h2>🚀 Funcionalidades</h2>

<h3>📋 Monitoramento Automático</h3>
<ul>
  <li>Captura automaticamente logs do <strong>Hunt Analyzer</strong> e <strong>Party Hunt</strong>.</li>
  <li>Reconhece e processa cada formato de forma independente.</li>
</ul>

<h3>💰 Loot Split</h3>
<ul>
  <li>Calcula quanto cada player deve pagar ou receber.</li>
  <li>Gera instruções no formato:
    <pre><code>PlayerA paga para PlayerB 5000 gps: transfer 5000 to PlayerB</code></pre>
  </li>
  <li>Salva histórico em arquivos <code>.txt</code>.</li>
</ul>

<h3>📊 Hunt Analyzer</h3>
<ul>
  <li>Extrai informações detalhadas: Início/Fim, Duração, XP, Loot, Supplies, Balance, Damage, Healing.</li>
  <li>Exporta para <code>HuntAnalyzer.csv</code> com cabeçalho padronizado.</li>
</ul>

<h3>🗂 Histórico</h3>
<ul>
  <li>Histórico salvo em:
    <ul>
      <li><code>Documentos/AutoShare/Historico Hunt Analyzer</code></li>
      <li><code>Documentos/AutoShare/Historico Party Analyzer</code></li>
    </ul>
  </li>
  <li>Acesso rápido ao histórico pelo menu da bandeja.</li>
</ul>

<h3>🔔 Notificações</h3>
<ul>
  <li>Exibe alertas sempre que:
    <ul>
      <li>Nova hunt é processada</li>
      <li>Divisão de loot é calculada</li>
      <li>Ocorre erro no processamento</li>
    </ul>
  </li>
</ul>

<h3>🔄 Atualizações Automáticas</h3>
<ul>
  <li>Verifica releases no GitHub.</li>
  <li>Baixa e executa automaticamente a nova versão, quando disponível.</li>
</ul>

<hr/>

<h2>🛠️ Arquitetura</h2>

<h3>📂 Estrutura de Código</h3>
<ul>
  <li><code>TrayApp.cs</code> → Interface tray + monitoramento</li>
  <li><code>PartyHuntService.cs</code> → Processa Party Hunt + loot split</li>
  <li><code>HuntAnalyzerService.cs</code> → Processa Hunt Analyzer e salva CSV</li>
  <li><code>UpdateService.cs</code> → Atualização automática</li>
  <li><code>FileService.cs</code> → Gerência de arquivos</li>
  <li><code>Player.cs</code> → Modelo de dados</li>
  <li><code>FormLootSplit.cs</code> → UI para exibir divisão de loot</li>
</ul>

<hr/>

<h2>📦 Instalação</h2>

<p>O instalador é gerado via <strong>Inno Setup</strong>.</p>

<h3>Opções:</h3>
<ul>
  <li>Atalho no Menu Iniciar</li>
  <li>Atalho na Área de Trabalho</li>
  <li>Início automático com o Windows</li>
</ul>

<h3>Processo:</h3>
<ol>
  <li>Baixe o último instalador em <a href="https://github.com/Grodrigues1998/AutoShare/releases">Releases</a>.</li>
  <li>Execute <code>AutoShareInstaller.exe</code>.</li>
  <li>O app ficará disponível na bandeja do Windows.</li>
</ol>

<hr/>

<h2>📖 Como Usar</h2>
<ol>
  <li>Inicie o AutoShare (minimizado no tray).</li>
  <li>Copie o resultado do Hunt Analyzer ou Party Hunt do Tibia.</li>
  <li>O AutoShare detecta automaticamente e processa:
    <ul>
      <li><strong>Hunt Analyzer</strong>: salva no <code>HuntAnalyzer.csv</code>.</li>
      <li><strong>Party Hunt</strong>: calcula divisão de loot e exibe janela.</li>
    </ul>
  </li>
  <li>Clique no ícone da bandeja → “Histórico” para abrir as pastas de registros.</li>
</ol>

<hr/>

<h2>🧪 Roadmap Futuro</h2>
<ul>
  <li>[ ] Dashboard com gráficos</li>
  <li>[ ] Integração com TibiaKit</li>
  <li>[ ] Exportar relatórios em PDF/Excel</li>
  <li>[ ] Sincronização em nuvem</li>
</ul>

<hr/>

<h2>📜 Licença</h2>
<p>Este projeto está sob a licença <strong>MIT</strong> – veja o arquivo <a href="LICENSE">LICENSE</a> para mais detalhes.</p>

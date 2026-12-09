Juris Dogma — Gestão Jurídica
Programa para escritórios de advocacia (previdenciário e trabalhista) com visual do Windows 11. Funciona totalmente offline, com os dados criptografados.
Primeiro uso
Rode o instalador `Juris-Dogma-Setup-1.6.0.exe` (ou extraia a versão portátil) (ex.: em `C:\Juris Dogma`) e abra `JurisDogma.exe`.
Escolha Criar o cofre do escritório: você será o administrador.
Guarde a chave de recuperação que aparece em seguida, imprimindo-a ou salvando-a fora do computador. Ela é a única forma de recuperar o acesso se todas as senhas de administrador forem esquecidas. Se ela e todas as senhas se perderem, ninguém consegue abrir os dados, nem o suporte. É o que garante que um ladrão também não consiga.
Nos outros computadores, escolha Já usamos em outro computador, aponte para a pasta de sincronização e entre com o seu usuário.
Atualizando da versão 1.1: basta substituir a pasta do programa. Na primeira abertura, os processos que estavam na ficha de cada cliente passam automaticamente para o novo módulo de Processos. O estado civil "Solteiro(a) (união estável)" vira "União estável". Atualize todas as máquinas: uma máquina ainda na 1.1 não enxerga processos, andamentos nem o financeiro.
Atualizando da versão 1.4: rode o novo instalador. Ao encontrar uma versão anterior, ele pergunta se você quer atualizar; os dados, o cofre e as configurações são mantidos. Depois:
em Configurações › Papel timbrado, envie as imagens do cabeçalho, do rodapé e da marca-d'água;
se você é advogado, cadastre o e-mail do Push quando o programa pedir.
Atualizando da versão 1.5: rode o novo instalador e escolha Atualizar. A partir da 1.6, as próximas versões chegam pelo próprio programa, em Atualização › Atualizações (veja abaixo como publicar).
Novidades da versão 1.6
Módulo Atualização (no menu, abaixo de Configurações), com duas abas:
Sobre: logotipo e versão do programa; versões do motor (Electron, Chromium, Node.js, V8), dos componentes de terceiros (pdfjs-dist, docx, jszip) e dos módulos; situação das tabelas dos cálculos e das integrações; e o aviso de uso dos dados do DataJud (CNJ), com a citação da fonte e a vedação de uso comercial (art. 4º, § 3º, da Portaria CNJ nº 160/2020, redação da Portaria nº 374/2026).
Atualizações: o botão Verificar e atualizar tudo faz, numa só ação: (1) procura versão nova no canal oficial, baixa, confere e pede a senha para instalar; (2) atualiza índices, taxas, salário mínimo e teto; (3) consulta alertas de segurança publicados para o Electron e os componentes e a data de fim do suporte do motor; (4) testa a chave do DataJud e o modelo do Claude configurado.
Aviso mensal para todos os usuários. Enquanto a varredura estiver vencida (mais de 30 dias), cada usuário vê um aviso ao entrar, no máximo uma vez por dia, e o menu Atualização mostra um selo.
Robô das tabelas. Ao entrar e a cada 6 horas, o programa consulta o Banco Central (INPC, IPCA, IPCA-E, SELIC e salário mínimo) e grava o que for novo. Antes de gravar, confere os meses já conhecidos com as tabelas oficiais embutidas: dado divergente, com lacuna ou fora da faixa é recusado. O teto do INSS chega pelo manifesto assinado de cada versão; também pode ser lançado à mão em Cálculos › Tabelas.
Trava dos cálculos. Antes de calcular, gerar o PDF, salvar no cliente ou levar ao documento, o programa confere se todas as tabelas estão em dia e íntegras. Se não estiverem, mostra o que falta e não deixa concluir até atualizar (botão Atualizar tabelas agora) ou, para quem tem permissão, lançar o valor oficial manualmente. Prazos considerados: INPC e IPCA até 20 dias após o fim do mês; IPCA-E e SELIC até 7 dias; salário mínimo e teto do ano novo a partir de 20 de janeiro.
Atualizações automáticas: como publicar uma versão
O programa só instala uma versão nova que venha com assinatura digital do Juris Dogma. A assinatura usa um par de chaves Ed25519:
a chave privada é criada no primeiro `npm run dist`, em `%USERPROFILE%\.juris-dogma\chave-privada-atualizacao.pem`, fora da pasta do projeto. Guarde uma cópia num pendrive em local seguro. Sem ela não dá para publicar atualizações automáticas; se ela vazar, alguém poderia assinar versões falsas (nesse caso, gere outra e distribua um instalador manual);
a chave pública vai para `src/chave-atualizacao.js` e é embutida no instalador.
Passo a passo (exemplo com o GitHub, gratuito; serve qualquer endereço https):
Crie um repositório (pode ser privado só para o código; a página de versões precisa ser pública) e anote o endereço.
No `package.json`, em `jurisDogma`, preencha `canalAtualizacao` com `https://github.com/USUARIO/REPO/releases/latest/download/atualizacao.json` e `baseInstalador` com `https://github.com/USUARIO/REPO/releases/download/v${version}/`.
Aumente a versão em `package.json` (sempre X.Y.Z; versões com `-beta` nunca vão para o canal), escreva as novidades em `NOTAS-DA-VERSAO.txt` e rode `npm run dist`. Ao final, `dist/atualizacao.json` sai assinado.
No GitHub, crie a versão (Release) com a etiqueta `vX.Y.Z`, sem marcar "pre-release", e anexe o instalador `Juris-Dogma-Setup-X.Y.Z.exe` e o `atualizacao.json`.
Na próxima varredura, os computadores do escritório encontram a versão, conferem a assinatura e o SHA-256 e instalam com a senha de um administrador.
O administrador também pode trocar o endereço do canal em Atualização › Atualizações. Isso não reduz a segurança: sem a assinatura, nada é instalado.
Novidades da versão 1.5
Papel timbrado por imagens. O cabeçalho e o rodapé desenhados pelo programa saíram: sem imagem, a margem fica em branco (só a numeração das páginas, que pode ser desligada). Em Configurações você envia três imagens:
cabeçalho e rodapé, que ocupam a largura da página;
marca-d'água, no centro, com a transparência escolhida.
Elas entram nos PDFs de cálculo, nos relatórios, no relatório LGPD do titular e nos documentos em Word e PDF. Na faixa do tipo de ação aparece, embaixo e em letra menor, o tipo de benefício. No cálculo da RMI, o tópico 1 virou uma planilha com o índice e o fator acumulado de cada mês.
Processos:
Doença / incapacidade (CID), ao lado da especialidade da perícia, com cerca de 190 doenças organizadas por especialidade. Ela vira uma etiqueta laranja, com o nome da doença em até 3 palavras, na lista e na capa do processo e na lista e na ficha do cliente.
Abas novas:
Andamentos junta o registro manual com a captura (DataJud e texto colado) e marca cada andamento como manual, capturado ou importado, com filtros;
Prazos é uma aba separada;
o Resumo traz cards nesta ordem: últimos andamentos, últimos prazos e agendamentos concluídos, prazos e agendamentos pendentes, e gestão de datas e valores.
O robô do DataJud faz uma nova tentativa em falhas passageiras e cita a fonte (CNJ), como exigem as regras de uso.
Menu recolhível pelo botão ☰, em três estados: completo, só ícones e oculto. Os nomes deslizam para baixo da área de conteúdo.
Compromissos (antiga "Agenda e prazos"):
Visualização: lista ou calendário mensal em tela cheia.
Cores por tipo: prazo, audiência, perícia, atendimento, requerimento/INSS, cobrança, diligência, reunião e atividade. Os vencidos ficam vermelhos e piscam de leve na primeira vez do dia.
Compromisso recorrente: ao concluir, cria o próximo no intervalo definido, por exemplo para consultar um requerimento a cada 30 dias.
Notificações: os responsáveis por um processo são avisados de alterações, andamentos (inclusive os capturados), compromissos e recebimentos. Cada aviso pode ser marcado como ciente ou reportado; reportar vira um compromisso para quem fez a ação ou, se a ação foi automática, para o responsável pelo processo. As notificações ficam ao lado da lista; no calendário, num botão.
Supervisão: acompanha os compromissos de estagiários e colaboradores — se foram visualizados, se estão em execução, se venceram, vencem hoje ou vão vencer. Também mostra a agenda do escritório (atendimentos, audiências, perícias e prazos de todos os advogados).
E-mail do Push: cada advogado cadastra o e-mail em que recebe o Push dos tribunais. Na primeira entrada o programa pede esse cadastro, que também fica em Configurações. Funciona assim:
o programa lê o e-mail ao entrar e a cada 20 minutos, só para leitura e sem marcar as mensagens como lidas;
cada publicação vira um pré-compromisso com o texto integral do e-mail;
Incluir abre o formulário já preenchido (tipo, data, hora, processo), com só o botão Salvar piscando;
Descartar pede confirmação e manda a publicação para as notificações, como ciente;
nada é criado sem confirmação.
A senha (de app) fica protegida pelo Windows, só no computador do usuário.
Financeiro:
Perfil novo, Gestor(a) financeiro(a).
Ler contrato (PDF ou Word): o programa identifica a forma de cobrança (êxito, valor fixo, entrada, parcelas, dia de vencimento, parcelas do benefício) e o cliente pelo CPF. Ele preenche o contrato mostrando os trechos que encontrou e espera a sua conferência antes de salvar. O arquivo é copiado para a pasta "05 Financeiro" do cliente.
Parcelas automáticas em Contas a receber.
Cobrança no mês seguinte: um compromisso de cobrança acompanha cada contrato parcelado; ao registrar o recebimento, ele passa sozinho para a parcela seguinte.
Contas a pagar: despesas, inclusive mensais, e repasses.
Lembrete no primeiro login do dia para o administrador e o gestor financeiro: recebimentos em atraso e contas a pagar vencidas ou vencendo em 7 dias.
Documentos: modelos em arquivo.
Pasta de modelos: carregue os seus modelos em Word (procuração, contrato, petição inicial, requerimento administrativo…) para a pasta de modelos, que por padrão fica no OneDrive, em "Juris Dogma/Modelos".
Modelo com marcadores `{{cliente.nome}}`, `{{cliente.qualificacao}}` etc.: o Word é gerado mantendo toda a formatação do seu arquivo.
Modelo sem marcadores (um documento antigo de outro cliente): use Ajustar com o Claude, também disponível em "Redigir com o Claude › Modelo base". O Claude só troca os dados da pessoa por marcadores e o programa preenche com os dados do cliente no computador; os dados do cliente atual não são enviados.
Relatórios em abas: Compromissos, Financeiro, Processos, Clientes e Gestão/LGPD. Há relatórios novos:
vencidos sem baixa, supervisão, recorrentes, notificações e Push;
contas a pagar e cobrança parcelada;
processos e clientes por doença (CID), processos por etiqueta e captura do robô.
Instalador: pergunta se você quer atualizar quando encontra uma versão anterior, e avisa antes de reinstalar a mesma versão ou de voltar para uma mais antiga. As telas de boas-vindas e de conclusão mostram o ícone do Juris Dogma.
Tamanho e desempenho:
o pacote leva só os idiomas português e inglês do Electron e só a parte necessária do pdf.js, com compressão máxima;
as buscas de clientes e de processos esperam a digitação terminar;
a lista de processos calcula o próximo prazo de cada um uma vez só.
Atualizando da versão 1.3: substitua a pasta do programa em todas as máquinas. Os dados continuam os mesmos. Depois, em Configurações › Papel timbrado dos cálculos, envie os logotipos do escritório e confira as cores.
Novidades da versão 1.4
PDF dos cálculos no padrão de juntada do escritório. Vale para todos os cálculos: atrasados, valor da causa previdenciário e trabalhista, RMI, tempo de contribuição, cobrança e rescisão.
Papel timbrado em todas as páginas: cabeçalho com o símbolo do escritório; rodapé com o logotipo, o endereço, o e-mail e o telefone; numeração "Página X de Y" e marca-d'água.
Página 1, o resumo do cálculo:
faixas com o tipo de cálculo e o tipo de ação;
nome do cliente e dados do benefício;
quadro de destaque com o valor principal e o valor por extenso (por exemplo, o valor da causa com o teto do JEF);
parâmetros informados, com os percentuais por extenso;
quadro dos valores discriminados.
Páginas seguintes: memória de cálculo em seções numeradas, com faixa de título:
demonstrativo mês a mês;
índices e taxas;
fórmulas;
conferência de uma parcela;
fundamentação e observações.
No final: local e data por extenso, linha de assinatura com o nome e a OAB do usuário, e a nota de rodapé.
Configuração: em Configurações › Papel timbrado dos cálculos você envia o símbolo e o logotipo (PNG, JPG, WEBP ou SVG), escolhe as cores e liga ou desliga a marca-d'água. O botão Gerar PDF de exemplo mostra o resultado.
Fontes: os títulos usam a fonte Rail se ela estiver instalada no Windows; senão, Cambria.
Salários direto do CNIS. Em Cálculos › RMI ou Tempo de contribuição, clique em Importar do CNIS e abra o PDF do Extrato Previdenciário baixado do Meu INSS (ou cole o texto do extrato). O programa:
reconhece o filiado, os vínculos, as remunerações e as contribuições (no contribuinte individual usa o salário de contribuição, não o valor pago);
soma as atividades concomitantes, limitadas ao teto (Tema 1.070 do STJ);
aponta para conferência os indicadores (PEXT, PREM-EXT, IREM-INDPEND, IREC-LC123…), os vínculos sem data de fim e os benefícios;
avisa se o CPF do extrato for diferente do CPF do cliente;
guarda o CNIS no cadastro do cliente, para ser usado depois sem importar de novo.
A RMI calculada passa para os outros cálculos previdenciários:
fica guardada no cadastro do cliente e é sugerida, com a DIB e a espécie, nos cálculos de atrasados e de valor da causa;
o resultado da RMI tem atalhos para "Valor da causa com esta RMI" e "Atrasados com esta RMI";
no tempo de contribuição, a média salarial é calculada do CNIS (100% desde 07/1994, corrigida até a DER), e o botão Calcular a RMI nesta regra leva a melhor regra, com a DIB e o tempo, para o cálculo da RMI;
quando a regra resulta em renda abaixo do salário mínimo, o PDF mostra a renda apurada e a elevação ao mínimo.
Atualizando da versão 1.2: substitua a pasta do programa em todas as máquinas. Os dados continuam os mesmos. Os processos antigos recebem a etiqueta pelo objeto/benefício e os campos novos ficam em branco. Os usuários que não são administradores passam a ter o acesso padrão do perfil, que o administrador pode ajustar em Usuários.
Novidades da versão 1.3
Endereço e naturalidade selecionáveis. UF e município vêm da lista oficial do IBGE (todos os municípios do Brasil, embutidos no programa). Digite o CEP e clique em Buscar para preencher UF, município, logradouro e bairro. Não é possível gravar um município fora da lista.
Retorno automático do atendimento. O "Responsável pelo atendimento" agora é escolhido entre os usuários do sistema. Ao salvar a ficha, o programa agenda o retorno do cliente na agenda desse usuário:
na data de retorno informada; ou
havendo documentos pendentes no checklist, daqui a N dias úteis (padrão 7, ajustável em Configurações › Atendimento).
Quando as pendências são resolvidas, o retorno automático é concluído sozinho.
Processos completos, no padrão dos sistemas jurídicos de mercado. O cadastro abre numa tela própria, com estes grupos de campos:
Dados do processo: grupo, pasta, número CNJ e número antigo, tribunal, UF, comarca/seção/subseção, vara/unidade judiciária, classe, assunto, objeto/benefício, sistema, instância, segredo de justiça e favorito.
Gestão: responsável, fase, status processual, detalhes, prognóstico, parceiro, origem, autor da inicial e do recurso, localizador e probabilidade de êxito.
Perícia, audiência e benefício: especialidade, perito, datas da perícia e da audiência (vão sozinhas para a agenda), NB, DER, DIB e DIP.
Datas e valores: contratação, distribuição, sentença, trânsito em julgado, execução, encerramento, valor da causa, outro valor, contingência, pedido e observação.
Partes: parte adversa, litisconsortes, terceiros, testemunhas.
Listas em vez de campo livre. Tribunal (todos os tribunais do país), comarca/seção/subseção (conforme o tribunal e a UF), vara, classe e assunto (tabelas do CNJ). O botão Preencher pelo DataJud traz classe, assunto, órgão julgador e data de ajuizamento direto do CNJ.
Robô de andamentos funcionando. Ele consulta a API pública do DataJud (CNJ), que reúne os dados enviados por todos os tribunais, e grava as movimentações novas na tela Andamentos, sem duplicar, marcadas como "novo". Decisões, sentenças, intimações e audiências geram uma tarefa "Analisar" na agenda do responsável. Ele roda a cada 6 horas (ajustável) enquanto o programa estiver aberto, e também pelo botão Capturar agora. Limites:
Não há dados do STF.
Processos em segredo de justiça não são divulgados pelo DataJud.
Pode haver atraso de 1 a 3 dias em relação ao site do tribunal.
Lista de processos com as colunas Processo, Cliente, Assunto, Vara, Último andamento e Prazos.
Etiquetas por tipo de benefício, na lista e na capa do processo, com filtro por cor:
🟡 amarela: incapacidade (auxílio por incapacidade temporária, aposentadoria por incapacidade permanente, auxílio-acidente);
🔵 azul: aposentadorias (idade, tempo de contribuição, especial, híbrida, rural, PcD, professor…);
🔴 vermelha: assistenciais (BPC/LOAS ao idoso e à pessoa com deficiência);
🟢 verde: pensão por morte;
🩷 rosa: salário-maternidade e demais benefícios.
Cor do tema na barra de título, no menu lateral e nos cabeçalhos das tabelas. O ícone do programa é o ícone padrão do Juris Dogma.
Login novo: caixa centralizada em fundo branco, botão de olho para ver a senha e aviso de CAPS LOCK ativado. Quando a senha está errada, o campo fica vermelho. Ao criar ou trocar uma senha, o campo "Repita a senha" fica vermelho no primeiro caractere diferente e verde quando confere.
Na tela de entrada, o campo não fica vermelho a cada caractere digitado. Isso permitiria descobrir a senha letra por letra.
Configurações:
Listas selecionáveis: inclua opções em qualquer lista do sistema (tipos de agenda, demandas, objetos, varas, classes, assuntos, parceiros, peritos etc.). O administrador também pode ocultar opções.
Permissões por usuário: o administrador libera ou bloqueia cada módulo e cada função sensível de cada usuário, por exemplo excluir, ver a senha gov.br, IA, financeiro de todos e exportar relatórios.
Redefinir senha: o administrador define uma senha provisória e o usuário é obrigado a criar uma nova no próximo acesso.
Cálculos de atrasados e de valor da causa em etapas, nos moldes funcionais do SONPREV:
Etapas: tipo → processo → período → benefício → valores recebidos/inacumuláveis → correção e juros → honorários → acréscimos/deduções.
Considera: evolução da renda (reajustes do INSS), 13º proporcional, prescrição quinquenal, benefícios inacumuláveis, renúncia ao excedente de 60 salários mínimos, honorários (Súmula 111 e Tema 1.105 do STJ) e RPV × precatório.
Correção: pelo Manual de Cálculos da Justiça Federal 2026 — INPC/IPCA-E com juros até 11/2021, SELIC de 12/2021 a 08/2025 e índice + taxa legal a partir de 09/2025 (EC 136/2025).
Memória de cálculo em todos os cálculos. Ela vem no resultado e no PDF, pronta para juntar ao processo, e traz os parâmetros informados, os índices e taxas mês a mês, as fórmulas, a conferência linha a linha e a fundamentação legal.
Novidades da versão 1.2
Tela inicial por perfil.
O administrador vê o painel gerencial (receita, processos, audiências, perícias, atendimentos), com filtros e cards configuráveis em Personalizar.
Advogados e estagiários veem a própria agenda:
vencidos no topo, em vermelho e negrito;
os do dia em amarelo e negrito;
os próximos em verde, com os dias que faltam e a estimativa de horas para concluir.
Clicar num prazo ou andamento abre o processo. Clicar num atendimento ou numa pendência de cadastro abre a ficha do cliente.
Módulo de Processos, integrado à ficha do cliente (botão Processos, logo abaixo de Abrir pasta no OneDrive), à agenda e ao financeiro.
Número CNJ: o número único é conferido (Res. CNJ 65/2008, dígito verificador). O tribunal é preenchido automaticamente e números duplicados são apontados.
Cadastro completo: área, fase, instância, polo, responsável e advogados, probabilidade de êxito, proveito estimado, etiquetas. Esses campos alimentam os relatórios e o painel.
Andamentos e prazos: registro livre de andamentos, que pode gerar o prazo na agenda contando dias úteis (com feriados nacionais e o recesso de 20/12 a 20/01) ou corridos. Há uma linha do tempo por processo.
Captura de andamentos: tela preparada para os robôs, com o endereço de consulta por tribunal, os processos monitorados e um histórico. A automação ainda não está ativa. Por enquanto, cole as movimentações copiadas do site do tribunal em Importar movimentações; o programa reconhece as datas e ignora as repetidas.
Financeiro, integrado a clientes e processos:
contratos de honorários (êxito, fixo ou misto, com parcelas);
contas a receber e inadimplência;
valores recebidos pelos clientes (RPV, precatório, alvará), com o cálculo automático do êxito;
repasses devidos a cada advogado, conforme o percentual definido no contrato.
Cadastro do cliente:
estado civil corrigido (Solteiro e União estável agora são opções separadas);
campos Indicação (texto livre) e Indicado por (CLIENTE, ADVOGADO, PARENTE ou OUTROS);
quadro Meu INSS, que copia o CPF (só os números) e a senha gov.br com um clique e abre o site do INSS. A área de transferência é apagada sozinha depois de 1 a 2 minutos, e copiar a senha pede a sua senha e fica na auditoria.
Temas mais coloridos, aplicados ao menu, à barra de título, aos títulos, aos cabeçalhos de tabela e aos cards, sem perder o visual limpo do Windows 11.
Telas que se adaptam ao tamanho da janela. Dá para usar o programa lado a lado com outro (Win + ←/→). Abaixo de 1100 px o menu vira uma barra de ícones; abaixo de 820 px, um botão ☰.
Permissões por perfil
Acesso padrão de cada perfil. O administrador pode mudar módulo por módulo e função por função de cada usuário, em Usuários › Editar.
	Administrador	Advogado	Gestor financeiro	Estagiário
Usuários e auditoria	sim	nunca	nunca	nunca
Painel gerencial e relatórios	sim	não	sim	não
Financeiro	completo	só os próprios repasses e contratos	completo	não
Clientes, processos, compromissos, cálculos e documentos	sim	sim	clientes, processos, compromissos (todos) e documentos	sim
Excluir clientes e anonimizar titular	sim	não	não	não
Excluir processos e gerar relatório do titular	sim	sim	não	não
Ver/copiar a senha gov.br e usar o Claude (IA)	sim	sim	não	não
Captura de andamentos (DataJud)	sim	sim	não	sim
Incluir opções nas listas	sim	sim	não	não
Supervisão de compromissos	sim	sim	não	não
Atualização: Sobre, varredura e robô das tabelas	sim	sim	sim	sim
Instalar nova versão do programa (com senha)	sim	não	não	não
Segurança
Banco de dados, backups e sincronização: criptografados com AES-256-GCM. A chave mestra é protegida pela senha de cada usuário (PBKDF2-SHA256, 600 mil iterações) e pela chave de recuperação. As senhas nunca são gravadas.
Login: cada erro de senha aumenta o tempo de espera para a próxima tentativa, mas o acesso nunca é bloqueado de forma permanente. A sessão é bloqueada após um período sem uso, configurável (15 minutos por padrão).
Usuários: o administrador cria quantos usuários quiser, sem limite, e define o que cada um acessa. As permissões também são conferidas no processo principal do programa, não só na tela. É obrigatório manter ao menos um administrador ativo, e desativar um usuário encerra o acesso dele em todas as máquinas.
Interface:
funciona isolada (sandbox), sem acesso direto ao disco;
abre apenas documentos e imagens das pastas dos clientes (nunca programas);
acessa só alguns sites autorizados (claude.ai, gov.br, INSS e sites de tribunais *.jus.br), sempre por HTTPS;
o PDF do CNIS é lido no próprio computador, pelo pdf.js (Mozilla), só para extrair o texto: sem executar código do arquivo e sem enviar nada pela internet;
os PDFs de cálculo são montados numa janela isolada, sem JavaScript e sem rede; o logotipo em SVG com código ativo é recusado;
as consultas ao DataJud, ao ViaCEP e ao IBGE são feitas pelo processo principal, com tempo limite e limite de tamanho, e a resposta é limpa antes de chegar à tela;
remove código de tudo o que é colado ou gerado no editor.
Executável: não pode ser usado como interpretador Node e não aceita depuração externa.
Atualizações:
só versões estáveis (X.Y.Z) do próprio Juris Dogma; versões beta, de teste ou de outro programa são recusadas;
o manifesto de cada versão tem assinatura digital Ed25519, conferida com a chave pública embutida; um servidor invadido ou um endereço trocado não conseguem forjar versões;
sem retrocesso: uma versão mais antiga que outra já vista é recusada (impede que um atacante reinstale uma versão vulnerável);
só https, com no máximo 5 redirecionamentos (todos https), tempo limite e limite de tamanho;
o instalador só é aceito com tamanho e SHA-256 exatos; arquivo recusado é apagado na hora; o resumo é conferido de novo imediatamente antes de executar;
instalar exige a permissão própria e a senha de quem instala (5 erros bloqueiam até sair e entrar de novo); a interface nunca informa endereço nem arquivo: só pode pedir para instalar o que o manifesto assinado descreveu;
downloads, instalações e recusas ficam registrados na auditoria;
os dados do Banco Central são conferidos contra as tabelas embutidas antes de entrar nos cálculos.
Senha gov.br do cliente: fica no cofre criptografado. Para exibi-la é preciso digitar a sua senha, e cada exibição fica registrada na auditoria.
LGPD
No cadastro: base legal do tratamento, termo de ciência (há um modelo pronto em Documentos) e as autorizações de uso de IA e de WhatsApp.
Auditoria (art. 37): registra quem acessou, alterou, exportou ou compartilhou dados, quando e em qual máquina.
Direitos do titular (art. 18): relatório completo em PDF e JSON (acesso e portabilidade), correção e anonimização.
IA: os dados pessoais são trocados por marcadores antes de ir ao Claude e restaurados no texto final. Isso é obrigatório quando o cliente não autorizou o uso de IA.
Minimização: o CPF aparece parcialmente oculto nas listas.
Relatórios: prazo de guarda vencido e compartilhamentos com IA.
Encarregado (DPO): nome e e-mail ficam em Configurações e aparecem nos termos.
Em caso de incidente (perda do computador, acesso indevido): troque as senhas, gere uma nova chave de recuperação, consulte a auditoria e avalie a comunicação à ANPD e aos titulares (art. 48).
Sincronização entre máquinas
Todas as instalações usam a mesma pasta compartilhada (uma pasta do OneDrive compartilhada com a equipe ou uma pasta de rede). Cada máquina trabalha offline e publica as próprias alterações, criptografadas, num arquivo só dela. Assim, as máquinas recebem as alterações umas das outras sem sobrescrever nada. Se o mesmo registro for editado em duas máquinas antes de sincronizar, prevalece a última versão salva.
Cálculos
Atrasados / liquidação de sentença e valor da causa previdenciário: em etapas, com o Manual CJF 2026 (veja as novidades da 1.3), usando a RMI calculada.
Importação do CNIS (PDF ou texto) para a RMI e o tempo de contribuição.
Tempo de contribuição e aposentadoria (EC 103/2019).
RMI.
Valor da causa trabalhista (inclui o rito).
Cobrança judicial, com o demonstrativo do crédito previsto no art. 524 do CPC, já considerando a Lei 14.905/2024, a ADC 58 e a EC 113/2021.
Rescisão trabalhista.
Tabelas e índices, atualizáveis pelo Banco Central. Inclui a tabela Taxa legal: os valores oficiais publicados pelo Banco Central substituem o cálculo SELIC − índice.
Todos terminam com a memória de cálculo. Antes de juntar um cálculo ao processo:
As tabelas são atualizadas pelo robô e conferidas automaticamente: com tabela vencida ou inconsistente, o cálculo não é concluído.
Confira os reajustes anteriores a 2010, que não estão embutidos.
Numa conferência com o SONPREV (BPC/LOAS), a diferença foi de R$ 0,02 no total. Ela vem da precisão dos índices: o SONPREV usa o número-índice e o Juris Dogma usa as variações mensais com 6 casas.
Gerar o instalador (.exe) no Windows
Requer o Node.js 22.13 ou superior e acesso à internet. Abra o Prompt de Comando (Windows + R, digite `cmd`). No PowerShell o `npm` costuma ser bloqueado pela política de scripts. Entre na pasta onde está o `package.json` e rode:
```
npm install
npm test
npm run dist
```
O `npm run dist` baixa antes a lista atualizada de municípios do IBGE (`npm run ibge`) e a embute no programa. Se o IBGE estiver fora do ar, a lista anterior é mantida. Se não houver nenhuma, o programa baixa a lista da UF na primeira vez que ela for usada e guarda uma cópia.
O `npm run dist` também cria (só na primeira vez) as chaves de assinatura das atualizações e, ao final, gera o `dist/atualizacao.json` assinado, se o canal estiver configurado (veja Atualizações automáticas).
O instalador e a versão portátil ficam na pasta `dist`, já com o ícone do Juris Dogma.

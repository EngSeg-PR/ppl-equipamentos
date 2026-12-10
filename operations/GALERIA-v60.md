# Fotos da galeria em inspeções e checklists — 10/12/2026

Adição solicitada pelo proprietário: permitir escolher fotos da fototeca/galeria do celular ao preencher inspeções e checklists. Esta autorização substitui a restrição de origem exclusivamente pela câmera da entrega44 para estas fotos.

O botão **Escolher da galeria** acompanha a opção existente de fotografar: evidências por item, identificação do responsável e fotos gerais do equipamento nos checklists PPL atuais. O seletor aceita imagens e não possui o atributo `capture`, permitindo que o aparelho ofereça sua fototeca. A confirmação **Usar esta foto** mostra uma prévia antes de incluir a imagem. Cancelar o seletor ou a prévia não cria foto nem rascunho.

A galeria funciona sem solicitar permissão de câmera. O aplicativo converte imagens decodificáveis pelo navegador para JPEG, limitado a1400pixels no maior lado, como nas capturas existentes. Arquivo acima de15MB, inválido ou não decodificável gera orientação e não entra no registro. Não há envio do arquivo original ou coleta de seus metadados EXIF. `captureMethod:gallery` informa a origem; `createdAt` registra o momento da inclusão no aplicativo, sem afirmar a data original da fotografia.

Mantidos os limites existentes:3 fotos por item e12 fotos gerais do equipamento. Validação de conclusão e restauração aceita câmera ou galeria. Imagens confirmadas seguem o armazenamento, PDF e envio já existentes. Assinatura, identificação, autorização e isolamento entre empresas conservam o funcionamento atual.

Integração sobre a main publicada `f7ca0ab`, preservando as entregas58 e59. Alterações de produto limitadas a `app.js`, `live-camera.js`, `ppl-checklist-form.js`, referências dos dois acessos e versão60 do cache. Sem migração, alteração de servidor ou mudança no aplicativo de avaliação visual. A versão efetivamente publicada e as verificações ficam registradas na retomada local.

Verificação concluída: `checklist-lifecycle.cjs` passou nos5 modos (online, offline, falha de rede, falha de PDF e falha de armazenamento), incluindo seleção nativa, imagem inválida/corrompida, cancelamento sem rascunho, conversão, câmera negada, recuperação, conclusão e PDF/envio. `ppl59-executant-ui.cjs` passou29 verificações com fotos gerais de câmera+galeria, validação de backup, formulário responsivo1440/390px e PDF offline; as capturas foram inspecionadas. `attention51-cache.cjs` conferiu206 recursos; `release60-offline.cjs` passou a atualização do cache59→60 e preservação do armazenamento. Todos os dados desses ensaios são sintéticos e locais; nenhum registro de teste foi criado em produção.

A seleção na fototeca de iPhone/Android físicos continua sujeita às opções e formatos disponibilizados pelo navegador do aparelho.

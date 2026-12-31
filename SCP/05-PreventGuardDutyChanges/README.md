## 📄 Política: `PreventGuardDutyChanges.json`

Essa SCP tem como objetivo **impedir alterações críticas no Amazon GuardDuty**, protegendo a capacidade de detecção de ameaças da organização. Ao negar ações como `DeleteDetector`, `StopMonitoringMembers` e `CreateFilter`, essa política evita que usuários mal-intencionados ou mal configurados desliguem, cortem ou silenciem o GuardDuty.

### 🔒 Ações bloqueadas

- Desligamento ou alteração do detector (`guardduty:DeleteDetector`, `guardduty:UpdateDetector`)
- Desligamento de protection plans das contas membro (`guardduty:UpdateMemberDetectors`)
- Alteração do auto-enable da organização (`guardduty:UpdateOrganizationConfiguration`)
- Saída da visão da administradora delegada (`guardduty:DisassociateFromAdministratorAccount`, `guardduty:DisassociateFromMasterAccount`)
- Remoção ou suspensão de contas membro (`guardduty:DisassociateMembers`, `guardduty:DeleteMembers`, `guardduty:StopMonitoringMembers`)
- Criação ou alteração de filtros de supressão (`guardduty:CreateFilter`, `guardduty:UpdateFilter`)
- Criação ou alteração de listas de IPs confiáveis (`guardduty:CreateIPSet`, `guardduty:UpdateIPSet`)
- Remoção ou alteração de listas de ameaças (`guardduty:DeleteThreatIntelSet`, `guardduty:UpdateThreatIntelSet`)
- Remoção ou alteração do export de findings (`guardduty:DeletePublishingDestination`, `guardduty:UpdatePublishingDestination`)

### 🛡️ Finalidade

Evitar que qualquer conta ou usuário consiga **cegar a detecção de ameaças** da organização. Esse tipo de ataque está associado à técnica MITRE ATT&CK:

- [T1562.001 – Impair Defenses: Disable or Modify Tools](https://attack.mitre.org/techniques/T1562/001/)

Essa proteção é fundamental para:

- Manter a detecção ativa em todas as contas da organização;
- Impedir que findings sejam suprimidos ou deixem de ser exportados;
- Garantir que contas não saiam da visão da administradora delegada;
- Reforçar a resposta a incidentes, que depende dos findings do GuardDuty.

---

## 🧩 Exceções permitidas

A política pode ser configurada para permitir que **apenas entidades confiáveis**, como roles federadas via AWS SSO, possam executar as ações bloqueadas:

- 🧑‍💼 Usuário(s) específico(s) do Identity Center ou IAM, ou a role do time de segurança na conta administradora delegada.

Essas exceções são definidas via `Condition` com `ArnNotLike`, no bloco `Deny`.

---

## ⚠️ Pontos de atenção

- **A Management account não é afetada por SCPs.** Ações como `DisableOrganizationAdminAccount`, feitas a partir dela, não são bloqueadas por esta policy.
- **A administradora delegada precisa da exceção.** É dela que partem as mudanças legítimas de auto-enable, membros, filtros e export.
- **Leitura continua liberada.** `GetFindings` e `ListFindings` não estão na lista, porque o time de segurança precisa delas no dia a dia.

---

## 📚 Documentação completa

Para uma explicação detalhada da motivação, estrutura e aplicação da política, leia:

👉 **[Série AWS SCP #05: Evasão de controles de Segurança - GuardDuty](https://medium.com/@rodrigocesar.bashrc)**
✍️ Autor: Rodrigo Cesar

---

## 🧪 Como testar

Antes de aplicar a SCP em produção:

1. Aplique em uma conta de **sandbox** ou em uma **OU de testes**;
2. Tente desligar o detector com um usuário padrão (ex.: `aws guardduty delete-detector --detector-id <id>`) e confirme o `AccessDenied` com menção a uma SCP;
3. Valide se as exceções (ex: roles SSO confiáveis) funcionam conforme esperado;
4. Confirme que a leitura de findings continua funcionando para o time de segurança.

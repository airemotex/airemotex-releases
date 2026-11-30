# AIRemoteX 用户服务协议与合规使用承诺 / Terms of Service & Acceptable Use Agreement

- **协议版本 / Terms Version**: `2026-11`
- **适用范围（中文）**: AIRemoteX 服务端（`aro-server`）、受控端（`aro-endpoint`）、桌面端（`aro-desktop`）、移动端（Android）及跨平台命令行/MCP 工具（`aro`）与配套公网云端 SaaS / 企业私有化商业服务。
- **Scope (English)**: AIRemoteX Server (`aro-server`), Managed Endpoint (`aro-endpoint`), Desktop Client (`aro-desktop`), Mobile App (Android), cross-platform CLI/MCP tool (`aro`), and accompanying Cloud SaaS / Enterprise Self-Hosted commercial services.

---

## 简体中文（权威条款）

> **核心红线提示**：仅限在本人合法拥有或已取得设备产权人/所在企业书面明确授权的计算机和服务器上运行 `aro-endpoint` 受控端；严禁用于任何电信网络诈骗、冒充身份或未经授权的远程控制。

在注册账号、接受工作空间邀请、安装运行 AIRemoteX 软件或使用任何相关服务前，请您仔细阅读并充分理解以下全部条款。点击「同意并继续」或「同意并加入」、在安装向导中勾选「我接受协议」继续安装、完成账号注册、传入命令行参数 `--accept-terms`，或以任何方式安装、运行、使用本软件及相关服务，即表示您已完整阅读、充分理解并承诺无条件遵守本协议全部条款。

### 一、设备合法授权、反电诈与机主主权铁律（核心合规红线）

1. **合法归属、企业授权与内部告知**：您承诺仅在**本人合法拥有**，或**已明确取得设备产权人/所在企业书面授权**的计算机和服务器上安装、运行 `aro-endpoint` 受控端服务，并**仅在授权范围内**实施远程运维与管理操作。若您代表企业或组织注册、管理或使用本软件，您声明并保证已获得该组织的合法授权并使该组织受本协议约束；在企业办公设备上启用屏幕截图、活跃会话查看、文件读取或进程巡检等功能前，您应自行确保已依法履行内部管理规章告知或取得终端实际使用人的必要同意，符合适用的劳动用工与个人信息保护法律法规。
2. **严禁涉诈冒充、未授权远控与反诈守护绕过**：**严禁将本软件用于任何电信网络诈骗（包括但不限于冒充国家机关、司法公安、金融机构、电信运营商或平台官方客服诱导他人安装受控端或协助操作），严禁任何未经授权的远程控制、私自监控、敏感信息窃取、木马/后门植入、网络攻击、勒索破坏、恶意挖矿、灰黑产控制“肉鸡”/僵尸网络、绕过安全机制或破坏计算机信息系统等一切违法违规行为。严禁以任何技术手段遮挡、篡改、抑制受控端首次绑定知情确认框与常驻反诈守护提示条，严禁滥用无头安装参数（`--accept-unattended-risk`）或将企业静默运行模式挪用于非自有外部公众终端。**受控端本地机主享有随时一键紧急断开并锁死远控连接（`owner_locked`）的不可剥夺权利。
3. **凭据与授权安全**：您应妥善保管账号密码、注册邮箱、API Key、设备绑定令牌（Bind Token）、证书凭据及商业授权文件，不得向无关第三方出借、转售、共享或公开泄露；因凭据泄露、保管不善或越权委派导致的全部操作与后果均视为您本人行为。

### 二、违法违规零容忍、风控冻结与配合执法声明

1. **零容忍处置与风控联动冻结**：本平台对电信网络诈骗、未授权远程控制及一切违法滥用行为采取**零容忍**态度。一旦平台通过安全风控发现（包括但不限于工作空间内多台物理设备在短周期内触发机主紧急锁死反诈阈值、工作空间名称触发涉诈冒充规则等）、或收到设备权利人/安全机构/监管部门举报存在违规嫌疑，平台有权在不预先通知的情况下，立即**冻结相关工作空间（`freeze`）并限制自助解冻**、暂停或封禁账号、吊销活跃会话与设备连接、终止全部服务，且**不予退还任何已支付费用**。
2. **审计留痕与依法配合调查**：平台将在法律允许与合规必要范围内，留存账号注册信息、协议同意版本与时间戳（`terms_version` / `terms_accepted_at`）、客户端与设备不可逆防滥用哈希标识、登录与设备绑定记录及操作审计日志；在收到有权司法机关、公安机关或网络安全监管部门依法出具的协查文书时，平台将依法予以配合并提供必要线索。
3. **法律责任自担与损害赔偿**：因您违反本协议、实施涉诈或未取得设备合法授权而引发的一切民事索赔、行政处罚及刑事法律责任，均由您**自行独立承担**；如因此给 AIRemoteX 开发方、运营方或任何第三方造成损失、索赔或监管处罚的，您同意承担全部赔偿责任（含合理维权与抗辩费用）。

### 三、AI 运维、第三方模型出网与零知识加密责任

1. **AI 建议仅供参考**：AIRemoteX 内置 AI 助手（包括您自备 BYOK 大模型 API 密钥或通过 MCP 接入的外部 AI 客户端）生成的故障排查建议、命令、PowerShell/系统脚本及文件变更方案仅供参考，不构成无差错或特定环境适用性保证。
2. **高权限执行、人工审批与异地备份**：`aro-endpoint` 默认以系统高权限（如 Windows `LocalSystem`）执行运维指令。您应对自己发起、确认及通过高危操作二次确认（`confirm_token`）批准执行的每一条命令与文件变更及其对目标系统产生的结果承担全部责任。对于生产环境及核心业务主机，强烈建议将设备设为 `protected` 保护级别、启用严格最小权限，并自行建立完善的定期与异地数据备份机制。
3. **第三方模型数据出网与脱敏边界**：当您自行配置第三方大模型服务（BYOK）、外部 MCP 客户端或即时通讯机器人时，相关探针与命令摘要将按您的配置直接传输至对应第三方服务商并受其服务条款与隐私政策约束。客户端内置凭据脱敏器仅为尽力而为的辅助减损机制（不构成零敏感信息出网的绝对保证，尤其在您主动关闭脱敏时），您应作为数据控制者自行确保相关数据传输符合个人信息保护、商业秘密及数据出境合规要求。
4. **零知识端到端加密密钥自持与遗失免责**：在启用零知识端到端加密（E2EE）的工作空间中，服务端仅全盲中转密文，永不保存明文工作区根密钥（`aro_wvk_...`）或独立 Vault 口令，修改或重置账号登录密码亦无法解封旧 Vault 密钥盒。**您必须自行妥善离线备份工作区根密钥；一旦根密钥与 Vault 口令同时遗失，历史加密输出、制品与备注在密码学上将永久无法解密，开发方与运营方客观上无法协助找回且不承担由此产生的数据不可用责任。**

### 四、商业授权、知识产权与防滥用规则

1. **专有软件保护与开源许可例外**：AIRemoteX 系商业专有软件，受著作权法与国际知识产权条约保护。除随附 `THIRD_PARTY_NOTICES.txt` 所列第三方开源组件在其各自开源许可证（如 MPL-2.0）下明确授予您的法定权利外，您不得对本软件进行反编译、反汇编、逆向工程、篡改内置验签公钥、绕过服务器硬件指纹绑定（`server_id`）或伪造、克隆、篡改商业授权文件（`license.json`），亦不得通过批量注册账号或篡改宿主硬件标识绕过免费版配额与槽位冷却限制。
2. **数字授权交付、到期规则与书面合同顺位**：私有化离线商业授权文件（`license.json`）与云端扩容兑换码均属一次性签发或核销的数字化授权凭据，除适用法律另有强制规定或双方另有书面约定外，**一经签发交付或核销激活即不支持无理由退换**。商业套餐或离线授权到期未续期的，系统将按产品规则限制新增绑定或在宽限期届满后暂停受控连接。若企业客户与运营方另行签署了盖章书面商业合同，商务与服务级别条款以该书面合同为准，但本协议第一、二章的安全合规红线在任何情况下均不可豁免或排除。

### 五、免责声明、责任上限与争议解决

1. **按现状提供**：本软件及配套云端中继服务按“现状（AS IS）”与“可用（AS AVAILABLE）”基础提供，不作任何明示或默示的适销性、特定用途适用性、零缺陷或绝对不中断保证。对于因公网波动、第三方云或大模型基础设施故障、不可抗力、用户配置错误或误操作导致的业务中断、数据丢失或间接利润损失，开发方与运营方不承担赔偿责任。
2. **商业责任上限**：在适用法律允许的最大范围内，因本协议或商业授权引发的任何争议，AIRemoteX 开发方与运营方承担的累计赔偿责任上限**不超过您在争议事件发生前十二（12）个月内就对应服务实际向运营方支付的费用总额**；免费版用户及未付费试用期间的赔偿责任上限为零。
3. **条款更新与可分割性**：运营方可根据法律法规与产品安全需要修订本协议并更新版本号。协议更新后您继续使用服务或再次确认，即视为接受修订后的条款。如本协议任何条款被有管辖权的法院认定为无效或不可执行，该条款应在最小必要范围内予以调整，且不影响其余条款的持续有效性与可执行性。
4. **适用法律与争议管辖**：本协议的订立、效力、解释、履行及争议解决，适用向您提供对应软件许可或服务的 AIRemoteX 运营/签约主体成立地法律（排除冲突法规则）。因本协议引起的或与本协议有关的任何争议，双方应友好协商解决；协商不成的，任何一方均应将争议提交该运营/签约主体所在地有管辖权的法院专属管辖（适用法律另有不可排除的强制性消费者保护管辖规定的除外）。

---

## English (Bilingual Counterpart)

> **Compliance Red Line**: Run the `aro-endpoint` agent ONLY on computers and servers that you legally own or have explicit written authorization from the hardware owner or your organization to manage; telecom fraud, impersonation, and unauthorized remote control are strictly prohibited.

Please read all terms below carefully before registering an account, accepting a workspace invitation, installing or running AIRemoteX software, or using any related service. By clicking "Agree & Continue" or "Agree & Join", selecting "I accept the agreement" in the setup wizard, completing registration, passing `--accept-terms` in the CLI, or installing, running, or using this software or any related service, you confirm that you have read, understood, and unconditionally agree to be bound by all terms of this Agreement.

### 1. Mandatory Device Authorization, Anti-Fraud & Local Owner Sovereignty (Core Compliance Red Line)

1. **Ownership, Organizational Authority & Workplace Notice**: You represent and warrant that you will install and run the `aro-endpoint` managed agent **exclusively on computers and servers that you legally own, or for which you have obtained explicit written authorization from the hardware owner or your organization**, and **solely within the scope of that authorization**. If you register or use the software on behalf of an organization, you warrant that you have authority to bind that organization to this Agreement, and that before enabling remote screenshots, session inspection, file reads, or process monitoring on workplace devices, you have provided all required employee or user notices and obtained any consents mandated by applicable employment and data privacy laws.
2. **Strict Prohibition of Telecom Fraud, Unauthorized Control & Guardrail Bypass**: **Using this software for any telecommunications or online fraud (including impersonating government, judicial, law enforcement, financial, telecom, or customer-support personnel to induce third parties to install the agent), or for any unauthorized remote control, covert surveillance, unauthorized data exfiltration, trojan/backdoor deployment, cyberattack, ransomware, cryptojacking, botnet/"zombie" host control, security bypass, or disruption of computer information systems is strictly prohibited. Tampering with, obscuring, or suppressing the endpoint's initial owner consent prompt or persistent anti-fraud guard bar, misusing headless flags (`--accept-unattended-risk`), or misapplying enterprise silent mode to external non-owned consumer devices is strictly prohibited.** Local device owners retain the unalienable right to trigger immediate emergency disconnect and local lock (`owner_locked`) at any time.
3. **Credential & License Protection**: You are responsible for safeguarding your account passwords, email credentials, API keys, bind tokens, certificates, and commercial license files. You may not resell, lend, share, or expose credentials to unauthorized third parties, and you are fully responsible for all activity conducted under your credentials.

### 2. Zero Tolerance for Abuse, Automated Freeze & Law Enforcement Cooperation

1. **Immediate Freeze, Risk Lockout & Termination**: We enforce a **zero-tolerance** policy against telecom fraud, unauthorized remote access, and illegal abuse. Upon detecting abusive activity or automated anti-fraud risk triggers (including multiple distinct physical hosts triggering local owner emergency lock within a rolling window or prohibited impersonation naming) or receiving a credible report from a device owner, security organization, or regulator, the platform operator may immediately **freeze the workspace (`freeze`) with self-unfreeze locked**, suspend or ban accounts, revoke active sessions and agent links, and terminate service without prior notice and **without refund**.
2. **Audit Retention & Law Enforcement Cooperation**: The platform retains registration records, accepted terms version and timestamp (`terms_version` / `terms_accepted_at`), irreversible anti-abuse client and hardware hash identifiers, login/device-binding records, and operational audit logs as permitted by law, and will cooperate with lawful inquiries, subpoenas, or orders from competent cybersecurity, law enforcement, and judicial authorities.
3. **Sole Legal Liability & Indemnification**: You bear **sole and exclusive civil, administrative, and criminal liability** for any violation of this Agreement, fraudulent conduct, or unauthorized device access, and agree to indemnify, defend, and hold harmless the AIRemoteX developers, platform operator, or any third party against all resulting claims, penalties, losses, or damages (including reasonable legal defense costs).

### 3. AI-Assisted Operations, Third-Party LLM Egress & Zero-Knowledge Encryption

1. **AI Output Is Advisory**: Diagnostics, commands, PowerShell/system scripts, and file edits generated by the built-in AI assistant (including user-supplied BYOK LLM API keys or external MCP AI clients) are provided for reference only and are not guaranteed to be error-free or fit for a specific environment.
2. **Privileged Execution, Human Approval & Backups**: `aro-endpoint` executes operations with elevated system privileges (such as Windows `LocalSystem`). You are solely responsible for every command and file change initiated or approved via human confirmation (`confirm_token`) and all resulting system effects. For production or critical business hosts, you are strongly advised to configure devices as `protected` tier, enforce least privilege, and maintain regular independent off-site backups.
3. **Third-Party Model Data Egress & Scrubbing Boundary**: When you configure third-party LLM providers (BYOK), external MCP clients, or chat integrations, operational outputs and context are transmitted per your configuration to those third-party providers under their respective terms and privacy policies. Built-in credential scrubbing is a best-effort safeguard (not a guarantee against all sensitive data egress, especially if disabled by you); as data controller, you are solely responsible for ensuring compliance with applicable personal data, trade secret, and cross-border data transfer laws.
4. **Zero-Knowledge E2EE Key Custody & Non-Recoverability**: In workspaces with zero-knowledge end-to-end encryption (E2EE) enabled, the server relays ciphertext blindly and never stores plaintext Workspace Vault Keys (`aro_wvk_...`) or Vault passphrases, nor can changing or resetting your account login password unwrap prior Vault keyboxes. **You must independently back up your Workspace Vault Key offline; if both the key and Vault passphrase are lost, historical encrypted outputs, artifacts, and notes become cryptographically unrecoverable, and neither the developers nor the operator can recover them or bear liability for resulting data unavailability.**

### 4. Commercial Licensing, Intellectual Property & Anti-Abuse Rules

1. **Proprietary Rights, Anti-Reverse-Engineering & Open-Source Carve-Out**: AIRemoteX is commercial proprietary software protected by copyright and intellectual property laws. Except to the extent expressly permitted by the applicable open-source licenses governing third-party components listed in `THIRD_PARTY_NOTICES.txt` (such as MPL-2.0), you may not decompile, disassemble, reverse-engineer, tamper with embedded verification public keys, circumvent server hardware fingerprint binding (`server_id`), forge or clone commercial license files (`license.json`), or bypass Free-tier device quotas and cooling limits via bulk account registration or host identifier manipulation.
2. **Digital License Delivery, Expiration & Written Contract Precedence**: Offline commercial license files (`license.json`) and cloud capacity redeem codes are digital entitlement credentials and, except where required by mandatory law or otherwise agreed in a signed writing, **are non-refundable and non-exchangeable once issued or redeemed**. Upon plan or license expiration without renewal, new enrollments are restricted or managed connections are suspended after any applicable grace period per product rules. Where an enterprise customer has executed a separate signed commercial contract with the operator, commercial terms in that contract prevail in case of conflict, provided that the compliance red lines in Sections 1 and 2 may never be waived.

### 5. Disclaimers, Limitation of Liability & Dispute Resolution

1. **"AS IS" Provision**: This software and any accompanying cloud relay services are provided **"AS IS"** and **"AS AVAILABLE"** without warranties of any kind, whether express or implied, including merchantability, fitness for a particular purpose, error-free operation, or uninterrupted availability. Neither the developers nor the platform operator shall be liable for indirect, incidental, or consequential damages, data loss, or business interruption caused by network outages, third-party cloud or LLM infrastructure failures, force majeure, misconfiguration, or operator error.
2. **Liability Cap**: To the maximum extent permitted by applicable law, the aggregate liability of the AIRemoteX developers and platform operator arising out of or relating to this Agreement or any commercial license shall **not exceed the total fees actually paid by you to the operator for the relevant service during the twelve (12) months immediately preceding the event giving rise to the claim** (and is zero for Free tier or unpaid trial usage).
3. **Updates & Severability**: The operator may revise these terms and update the terms version when required by law or security operations. Continued use or re-confirmation after an update constitutes acceptance of the revised terms. If any provision of this Agreement is held invalid or unenforceable by a court of competent jurisdiction, that provision shall be enforced to the maximum permissible extent and the remaining provisions shall remain in full force and effect.
4. **Governing Law & Jurisdiction**: This Agreement, its validity, interpretation, performance, and any disputes arising out of or relating to it shall be governed by the laws of the jurisdiction in which the contracting or operating AIRemoteX entity providing the relevant software or service is established, excluding its conflict-of-law rules. Any dispute not resolved through amicable negotiation shall be submitted to the exclusive jurisdiction of the competent courts located at that entity's place of establishment, except where non-waivable statutory consumer protection laws mandate otherwise.

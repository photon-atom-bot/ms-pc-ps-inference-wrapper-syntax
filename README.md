# Sintaxe do wrapper de inferência LLM

Dedicated Microsoft PC Management validator consumer. This repository invokes exactly one validation from the upstream reusable suite; it does not duplicate the source implementation.

- **Validator ID:** `ps-inference-wrapper-syntax`
- **Purpose:** Verificar estaticamente o script de linha de comando que invoca inferência LLM.
- **What it checks:** Valida que a gramática PowerShell do entry point de inferência é analisável e reporta erros de parse.
- **Suite:** [pinned upstream reusable workflow](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/.github/workflows/microsoft-pc-management-validation-suite.yml)
- **Pinned source revision:** `797d19f43d102209b4a4409535e5d1bc229c5aec`

## Upstream implementation

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/powershell/Invoke-LlmInference.ps1`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/powershell/Invoke-LlmInference.ps1)

## Test evidence

- No dedicated test file; this consumer runs the source-script syntax validator.

## Invocation

On push to `main`, pull requests to `main`, or manual dispatch, `.github/workflows/validate-upstream.yml` calls the upstream suite with `validator_id: ps-inference-wrapper-syntax` and the pinned SHA above. Update both pins together when intentionally upgrading the suite/source revision.

The upstream validator command is:

```text
cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && pwsh -NoLogo -NoProfile -Command '$t=$null;$e=$null;[System.Management.Automation.Language.Parser]::ParseFile((Resolve-Path "powershell/Invoke-LlmInference.ps1").Path,[ref]$t,[ref]$e)>$null;if($e.Count){$e;exit 1}'
```

## Limitations

- Não há teste dedicado localizado para esse wrapper; parse não comprova execução do backend nem compatibilidade do modelo.
- Requer PowerShell 7 (`pwsh`), sem dependência de módulo externo.

This consumer reports upstream validation results; it does not patch or conceal failures in the source repository.

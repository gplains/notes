
---
title:ZABBIX API での template/host のエクスポート(PS1版)-ZBX7.2対応
---
# ZABBIX API での template/host のエクスポート(PS1版)-ZBX7.2対応

## 目的

- host/templateのRESTでのエクスポート

## 順序

- REST問い合わせするタネを作る

## REST問い合わせするタネを作る

- WebUI(フロントエンド) → ユーザー → APIトークン

## 実際

以下Copilot氏に書きだしてもらったコード



- 対象はZabbix 7.2-8.0
- PowerShell は7.x 系

```
#Requires -Version 7

$ApiUrl  = "https://zabbix.example.local/zabbix/api_jsonrpc.php"
$Token   = "xxxxxxxxxxxxxxxxxxxxxxxx"

$ExportRoot = "C:\ZabbixExport"

$Now = Get-Date -Format "yyyyMMdd-HHmmss"
$ExportDir = Join-Path $ExportRoot $Now

New-Item `
    -ItemType Directory `
    -Force `
    -Path $ExportDir | Out-Null

$Headers = @{
    Authorization = "Bearer $Token"
}

function Invoke-ZbxApi {

    param(
        [string]$Method,
        [hashtable]$Params = @{}
    )

    $Body = @{
        jsonrpc = "2.0"
        method  = $Method
        params  = $Params
        id      = 1
    }

    $Result = Invoke-RestMethod `
        -Uri $ApiUrl `
        -Method Post `
        -Headers $Headers `
        -ContentType "application/json-rpc" `
        -Body ($Body | ConvertTo-Json -Depth 100) `
        -SkipCertificateCheck

    if ($Result.error) {
        throw "$Method failed : $($Result.error.data)"
    }

    return $Result
}

function Export-RawJson {

    param(
        [string]$Method,
        [hashtable]$Params,
        [string]$FileName
    )

    Write-Host "[RAW ] $Method"

    $Result = Invoke-ZbxApi `
        -Method $Method `
        -Params $Params

    $Result.result |
        ConvertTo-Json -Depth 100 |
        Set-Content `
            -Encoding UTF8 `
            (Join-Path $ExportDir $FileName)
}

function Export-Config {

    param(
        [string]$Type,
        [array]$Ids,
        [string]$FileName
    )

    Write-Host "[CONF] configuration.export ($Type)"

    $Params = @{
        options = @{
            $Type = $Ids
        }
        format = "json"
    }

    $Result = Invoke-ZbxApi `
        -Method "configuration.export" `
        -Params $Params

    $Result.result |
        Set-Content `
            -Encoding UTF8 `
            (Join-Path $ExportDir $FileName)
}

#
# RAW EXPORT
#

Export-RawJson `
    "hostgroup.get" `
    @{
        output = "extend"
    } `
    "hostgroup-raw.json"

Export-RawJson `
    "template.get" `
    @{
        output = "extend"

        selectGroups = "extend"
        selectTags = "extend"
        selectMacros = "extend"
    } `
    "template-raw.json"

Export-RawJson `
    "host.get" `
    @{
        output = "extend"

        selectGroups = "extend"
        selectInterfaces = "extend"
        selectInventory = "extend"
        selectParentTemplates = "extend"
        selectTags = "extend"
    } `
    "host-raw.json"

Export-RawJson `
    "item.get" `
    @{
        output = "extend"

        selectHosts = @(
            "hostid",
            "host"
        )

        selectTags = "extend"
    } `
    "item-raw.json"

Export-RawJson `
    "trigger.get" `
    @{
        output = "extend"

        expandExpression = $true
        expandDescription = $true

        selectHosts = "extend"
        selectTags = "extend"
        selectDiscoveryRule = "extend"
    } `
    "trigger-raw.json"

Export-RawJson `
    "action.get" `
    @{
        output = "extend"

        selectOperations = "extend"
        selectFilter = "extend"
    } `
    "action-raw.json"

Export-RawJson `
    "mediatype.get" `
    @{
        output = "extend"
    } `
    "mediatype-raw.json"

#
# CONFIG EXPORT
#

$TemplateIds =
(
    Invoke-ZbxApi `
        "template.get" `
        @{
            output = @("templateid")
        }
).result.templateid

Export-Config `
    "templates" `
    $TemplateIds `
    "template-export.json"

$HostIds =
(
    Invoke-ZbxApi `
        "host.get" `
        @{
            output = @("hostid")
        }
).result.hostid

Export-Config `
    "hosts" `
    $HostIds `
    "host-export.json"

Write-Host ""
Write-Host "Export completed."
Write-Host $ExportDir
```
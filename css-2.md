@using Bitts.Client.Components.Atoms.Button
@using Bitts.Client.Components.Atoms.CheckBox
@using Bitts.Client.Components.Atoms.DownloadLink
@using Bitts.Client.Components.Atoms.DropdownList
@using Bitts.Client.Components.Atoms.Label
@using Bitts.Client.Components.Atoms.TextBox
@using Bitts.Client.Components.Molecules.AlertMessage
@using Bitts.Client.Components.Molecules.CheckBoxGroup
@using Bitts.Client.Components.Molecules.CheckBoxListField
@using Bitts.Client.Components.Molecules.ChatBotIcon
@using Bitts.Client.Components.Molecules.CheckBoxListGroup
@using Bitts.Client.Components.Molecules.DateRangeField
@using Bitts.Client.Components.Molecules.DateRangeGroup
@using Bitts.Client.Components.Molecules.DateTimeInputGroup
@using Bitts.Client.Components.Molecules.DropdownListField
@using Bitts.Client.Components.Molecules.DropdownListGroup
@using Bitts.Client.Components.Molecules.FieldLabel
@using Bitts.Client.Components.Molecules.FormField
@using Bitts.Client.Components.Molecules.FormSection
@using Bitts.Client.Components.Molecules.HelpText
@using Bitts.Client.Components.Molecules.IconTextBox
@using Bitts.Client.Components.Molecules.InputField
@using Bitts.Client.Components.Molecules.InputGroup
@using Bitts.Client.Components.Molecules.PageHeader
@using Bitts.Client.Components.Molecules.RadioButtonFiled
@using Bitts.Client.Components.Molecules.RadioButtonGroup
@using Bitts.Client.Components.Molecules.TextAreaField
@using Bitts.Client.Components.Molecules.TextAreaGroup
@using Bitts.Client.Components.Molecules.ValidateErrorListField
@using Bitts.Client.Components.Organisms.CirculationFlowDataGrid
@using Bitts.Client.Components.Organisms.EmployeeSelector
@using Bitts.Client.Components.Organisms.EmployeeSelectorCard
@using Bitts.Client.Components.Organisms.ApplicantSectionSelector
@using Bitts.Client.Components.Organisms.PastApplicationSelectModal
@using Bitts.Client.Services
@using Bitts.Client.ViewModels.BusinessTrip
@using Bitts.Client.ViewModels.BusinessTrip.TemporaryReturn
@using Bitts.Shared.Application.Contracts.Const
@using Bitts.Shared.Application.Contracts.Extensions
@using Bitts.Shared.Application.Contracts.Services
@using MudBlazor
@implements IDisposable

@inject NavigationManager NavigationManager
@inject IBittsLoadingService BittsLoadingService
@inject ICustomDialogService DialogService
@inject TemporaryReturnTripApplicationVM _vm
@inject IJSRuntime JSRuntime

<!-- ページ最上部にアンカーポイントを追加 -->
<div id="top" style="position: relative; top: -100px; visibility: hidden;"></div>

<div class="d-flex flex-column" style="background: linear-gradient(135deg, #e8edf5 0%, #f4f6fb 60%, #eef1f8 100%); min-height: 100vh;">
    <div class="container-fluid flex-grow-1 py-4">
        <div class="row justify-content-center">
            <div class="col-12 col-lg-10 col-xl-9 col-xxl-8 mb-5">

                <!-- ページヘッダーカード -->
                <div class="rounded-4 shadow mb-4 overflow-hidden" style="background: linear-gradient(135deg, #1a3a6b 0%, #2563b0 60%, #3b82d0 100%);">
                    <div class="px-4 py-4 d-flex align-items-center justify-content-between flex-wrap gap-3">
                        <div class="d-flex align-items-center gap-3">
                            <div class="rounded-3 d-flex align-items-center justify-content-center"
                                 style="width:52px; height:52px; background: rgba(255,255,255,0.18); backdrop-filter: blur(4px);">
                                <i class="bi bi-airplane-fill fs-4 text-white"></i>
                            </div>
                            <div>
                                <h4 class="fw-bold text-white mb-1" style="letter-spacing:.02em;">一時帰国申請</h4>
                                <span class="badge rounded-pill px-2 py-1" style="background:rgba(255,255,255,.2); color:#fff; font-size:.7rem; font-weight:500; letter-spacing:.03em;">
                                    @(_vm.ApplicationNo.HasValue ? $"No. {_vm.ApplicationNo}" : "新規作成") ・ @(_vm.ApplicationStatus == (int)ApplicationStatusConst.Draft ? "下書き" : "承認依頼済")
                                </span>
                            </div>
                        </div>
                        @if (ApplicationMode == ApplicationModeConst.Create)
                        {
                            <button type="button" class="btn btn-sm fw-semibold px-3 py-2 rounded-3"
                                    style="background: rgba(255,255,255,0.18); color:#fff; border:1.5px solid rgba(255,255,255,0.35); backdrop-filter:blur(4px);"
                                    @onclick="OnCreateReferenceClick">
                                <i class="bi bi-files me-1"></i>既存申請書から複製
                            </button>
                        }
                    </div>
                    <!-- ヘッダー下部の装飾ライン -->
                    <div style="height:4px; background: linear-gradient(90deg, #60a5fa, #a78bfa, #f472b6);"></div>
                </div>

                <!-- メインコンテンツカード -->
                <div class="rounded-4 shadow-sm bg-white" style="border: 1px solid #e2e8f0;">

                    <div class="px-4 pt-4">
                        <!-- メッセージ表示エリア -->
                        <div id="message-summary" style="scroll-margin-top: 60px;">
                            <BittsAlertMessage @bind-Message="_errorMessage"
                                               MessageType="BittsAlertMessageType.Error" />
                            <BittsAlertMessage @bind-Message="_successMessage"
                                               MessageType="BittsAlertMessageType.Success" />
                        </div>
                    </div>

                <!-- フォームセクション -->
                <EditForm id="temporary-return-form"
                          Model="_vm"
                          OnValidSubmit="OnValidSubmit"
                          OnInvalidSubmit="OnInvalidSubmit">
                    <!-- 入力のポイントバナー -->
                    <div class="mx-4 mt-3 mb-1 rounded-3 p-3 d-flex flex-column flex-md-row justify-content-between align-items-center gap-3"
                         style="background: linear-gradient(90deg, #eff6ff 0%, #eef2ff 100%); border: 1px solid #c7d2fe;">
                        <div class="flex-grow-1">
                            <div class="fw-semibold mb-1" style="color:#4f46e5; font-size:.875rem;">
                                <i class="bi bi-lightbulb-fill me-2" style="color:#f59e0b;"></i>入力のポイント
                            </div>
                            <div style="color:#6b7280; font-size:.8rem; line-height:1.6;">
                                <span class="me-3"><i class="bi bi-check-circle-fill me-1" style="color:#6366f1;"></i>複数行入力できる項目は適宜改行して見やすくしてください</span>
                                <span><i class="bi bi-check-circle-fill me-1" style="color:#6366f1;"></i>枠内に収まるように入力してください</span>
                            </div>
                        </div>
                        <div class="flex-shrink-0">
                            <a href="http://hqwp01.nichia.local/bitts/input_sample_03/"
                               target="_blank" rel="noopener noreferrer"
                               class="btn btn-sm fw-semibold rounded-3"
                               style="background:#4f46e5; color:#fff; font-size:.78rem; border:none;">
                                <i class="bi bi-journal-text me-1"></i>記入例を見る
                                <i class="bi bi-box-arrow-up-right ms-1 opacity-75"></i>
                            </a>
                        </div>
                    </div>

                    <!-- 申請情報セクション -->
                    <div class="mx-4 mt-3 mb-2 rounded-3 p-3" style="background:#f5f3ff; border:1px solid #c7d2fe;">
                        <div class="d-flex align-items-center gap-2 mb-2">
                            <i class="bi bi-info-circle-fill" style="color:#6366f1;"></i>
                            <span class="fw-semibold" style="color:#4f46e5; font-size:.875rem;">申請情報</span>
                        </div>
                        <div class="d-flex flex-column gap-2">
                            <div class="d-flex align-items-center">
                                <span class="text-muted me-3" style="min-width:80px; font-size:.8rem;">申請番号</span>
                                <span class="fw-bold text-primary" style="font-size:.875rem;">@_vm.ApplicationNoDisplayText()</span>
                            </div>
                            <div class="d-flex align-items-center">
                                <span class="text-muted me-3" style="min-width:80px; font-size:.8rem;">申請書分類</span>
                                <span class="badge rounded-pill px-3 py-1 fw-semibold"
                                      style="background: linear-gradient(90deg,#3b82f6,#6366f1); color:#fff; font-size:.78rem; letter-spacing:.03em;">
                                    <i class="bi bi-airplane me-1"></i>一時帰国(里帰り)・慶弔帰国申請
                                </span>
                            </div>
                        </div>
                    </div>

                    <DataAnnotationsValidator />
                    <div id="validation-summary" class="mx-4 mt-2" style="scroll-margin-top: 60px;">
                        <ValidationSummary class="text-danger mb-1" />
                        <ValidateErrorListField Errors="@_validateInputErrorList"
                                                Title="入力内容に不備があります"
                                                FooterText="上記のエラーを修正してから再度送信してください。" />
                    </div>

                    <div class="px-4 pb-4">
                    <!-- 出張者情報セクション -->
                    <BittsFormSection Title="出張者情報" Icon="airplane" Compact="true">
                        <div class="d-inline-flex flex-column gap-3 mb-2">
                            <!-- 出張者 -->
                            <div>
                                <BittsFieldLabel LabelText="出張者" Icon="person-fill" IsRequired="true" />
                                <BittsEmployeeSelectorCard EmployeeCode="@_vm.GoEmployeeCode"
                                                           EmployeeCodeChanged="@ChangeGoEmployee"
                                                           IsRequired="true" />
                            </div>
                        </div>
                        <!-- 申請部署 -->
                        <div>
                            <div class="mb-2">
                                <div class="row">
                                    <div class="col-xxl-12 col-md-8 col-12">
                                        <BittsApplicantSectionSelector Value="@_vm.ApplicantSectionName"
                                                                       ValueChanged="@ChangeApplicantSectionName"
                                                                       LabelText="申請部署"
                                                                       Icon="building"
                                                                       IsRequired="true"
                                                                       ButtonText="部署を検索して選択" />
                                        <BittsHelpText Text="出張目的に応じて、回覧したい部署を選択してください" />
                                    </div>
                                </div>
                            </div>
                        </div>
                        <!-- 本人連絡先 -->
                        <div class="mb-2">
                            <div class="row">
                                <div class="col-xxl-4 col-md-6 col-12">
                                    <BittsInputField LabelText="本人連絡先"
                                                     Icon="telephone-fill"
                                                     @bind-Value="_vm.PersonalContact"
                                                     MaxLength="128"
                                                     IsRequired="true" />
                                </div>
                            </div>
                        </div>
                    </BittsFormSection>

                    <!-- 帰国者情報セクション -->
                    <BittsFormSection Title="帰国者情報" Icon="people" Compact="true">
                        <BittsHelpText Text="帰国する家族がいる場合は「＋」ボタンで追加してください（任意）" />

                        @foreach (var returnee in _vm.Returnees)
                        {
                            var row = returnee;
                            <div class="row g-2 mb-2 align-items-center">
                                <div class="col-md-5 col-5">
                                    <BittsInputGroup PrependText="続柄"
                                                     PrependTextWidth="60"
                                                     @bind-Value="row.PostedSubsidiaryAbbreviation"
                                                     MaxLength="64"
                                                     IsRequired="false" />
                                </div>
                                <div class="col-md-5 col-5">
                                    <BittsInputGroup PrependText="氏名"
                                                     PrependTextWidth="60"
                                                     @bind-Value="row.Name"
                                                     MaxLength="64"
                                                     IsRequired="false" />
                                </div>
                                <div class="col-auto">
                                    <button type="button" class="btn btn-sm rounded-3"
                                            style="background:#fff0f0; color:#ef4444;"
                                            @onclick="() => _vm.RemoveReturnee(row)">
                                        <i class="bi bi-x-lg"></i>
                                    </button>
                                </div>
                            </div>
                        }

                        <div class="mt-2">
                            @if (_vm.Returnees.Count < TemporaryReturnTripApplicationVM.MaxReturnees)
                            {
                                <button type="button" class="btn btn-sm fw-semibold rounded-3 px-3"
                                        style="background:#eff6ff; color:#2563eb; border:1px solid #bfdbfe;"
                                        @onclick="OnAddReturneeClick">
                                    <i class="bi bi-plus-circle-fill me-1"></i>帰国者を追加@(_vm.Returnees.Count >= TemporaryReturnTripApplicationVM.ReturneeWarningThreshold ? $" (残り{TemporaryReturnTripApplicationVM.MaxReturnees - _vm.Returnees.Count}人)" : "")
                                </button>
                            }
                            else
                            {
                                <span class="badge rounded-pill px-3 py-2" style="background:#f1f5f9; color:#64748b; font-size:.78rem;">
                                    <i class="bi bi-info-circle me-1"></i>最大@(TemporaryReturnTripApplicationVM.MaxReturnees)人まで追加可能です。
                                </span>
                            }
                        </div>
                    </BittsFormSection>

                    <!-- 帰国情報セクション -->
                    <BittsFormSection Title="帰国情報" Icon="geo-alt" Compact="true">

                        <!-- サブグループ 1: 目的・理由 -->
                        <div class="mb-4">
                            <div class="d-flex align-items-center gap-1 mb-2">
                                <span class="badge rounded-circle d-flex align-items-center justify-content-center"
                                      style="width:22px; height:22px; background:#6366f1; color:#fff; font-size:.7rem;">1</span>
                                <span class="fw-semibold" style="color:#4f46e5; font-size:.8rem;">目的・理由</span>
                            </div>
                            <div class="ps-3" style="border-left: 2px solid #e0e7ff;">
                                <!-- 帰国目的 -->
                                <div class="mb-2">
                                    <BittsFieldLabel LabelText="帰国目的" Icon="question-circle" IsRequired="true" />
                                    <BittsRadioButtonGroup TValue="int?"
                                                           Name="homecoming-purpose"
                                                           SelectedValue="@_vm.HomecomingPurpose"
                                                           SelectedValueChanged="@((v) => _vm.HomecomingPurpose = v)"
                                                           Options="@_vm.HomecomingPurposeOptions"
                                                           IsInline="true" />
                                </div>

                                @if (_vm.HomecomingPurpose == 1)
                                {
                                    <!-- 一時帰国回数（「一時帰国」選択時のみ表示） -->
                                    <div class="mb-2" style="max-width: 200px;">
                                        <BittsInputField LabelText="一時帰国回数"
                                                         Icon="123"
                                                         @bind-Value="_vm.TemporaryReturnCount"
                                                         MaxLength="10" />
                                    </div>
                                }

                                @if (_vm.HomecomingPurpose == 2)
                                {
                                    <!-- 帰国理由（「慶弔帰国」選択時のみ表示） -->
                                    <div class="mb-2">
                                        <BittsTextAreaField LabelText="帰国理由"
                                                            Icon="chat-left-text"
                                                            @bind-Value="_vm.ReturnReason"
                                                            MaxLength="128"
                                                            Rows="2"
                                                            IsRequired="true"
                                                            ShowCharacterCount="true" />
                                    </div>
                                }
                            </div>
                        </div>

                        <!-- サブグループ 2: 帰国先・対象期間 -->
                        <div class="mb-4">
                            <div class="d-flex align-items-center gap-1 mb-2">
                                <span class="badge rounded-circle d-flex align-items-center justify-content-center"
                                      style="width:22px; height:22px; background:#6366f1; color:#fff; font-size:.7rem;">2</span>
                                <span class="fw-semibold" style="color:#4f46e5; font-size:.8rem;">帰国先・対象期間</span>
                            </div>
                            <div class="ps-3" style="border-left: 2px solid #e0e7ff;">
                                <div class="mb-2">
                                    <BittsTextAreaField LabelText="帰国先(住所)"
                                                        Icon="house"
                                                        @bind-Value="_vm.ReturnAddress"
                                                        MaxLength="128"
                                                        Rows="2"
                                                        IsRequired="true"
                                                        ShowCharacterCount="true" />
                                </div>

                                <div class="mb-2">
                                    <BittsFieldLabel LabelText="帰国対象年月" Icon="calendar3" IsRequired="true" />
                                    <div class="input-group" style="max-width: 220px;">
                                        <span class="input-group-text" style="background:#f5f3ff; border-color:#c7d2fe;"><i class="bi bi-calendar3" style="color:#6366f1;"></i></span>
                                        <input type="text"
                                               class="form-control"
                                               maxlength="4"
                                               placeholder="YYYY"
                                               style="text-align:center;"
                                               @bind="_vm.TargetYear" />
                                        <span class="input-group-text">年</span>
                                        <input type="text"
                                               class="form-control"
                                               maxlength="2"
                                               placeholder="MM"
                                               style="text-align:center;"
                                               @bind="_vm.TargetMonth" />
                                        <span class="input-group-text">月</span>
                                    </div>
                                    <BittsHelpText Text="帰国の対象となる年月を入力してください（例: 2025年7月）" />
                                </div>
                            </div>
                        </div>

                        <!-- サブグループ 3: スケジュール -->
                        <div class="mb-2">
                            <div class="d-flex align-items-center gap-1 mb-2">
                                <span class="badge rounded-circle d-flex align-items-center justify-content-center"
                                      style="width:22px; height:22px; background:#6366f1; color:#fff; font-size:.7rem;">3</span>
                                <span class="fw-semibold" style="color:#4f46e5; font-size:.8rem;">スケジュール</span>
                            </div>
                            <div class="ps-3" style="border-left: 2px solid #e0e7ff;">
                                <!-- 往路 -->
                                <div class="mb-2">
                                    <BittsFieldLabel LabelText="往路（出発）" Icon="arrow-right-circle" IsRequired="true" />
                                    <div class="row g-2 mb-2 align-items-end">
                                        <div class="col-md-6">
                                            <BittsDateTimeInputGroup @bind-DateValue="_vm.GoDate"
                                                                     @bind-HourValue="_vm.GoTime"
                                                                     @bind-MinuteValue="_vm.GoMinutes"
                                                                     IsRequired="true"
                                                                     ShowTime="true" />
                                        </div>
                                        <div class="col-md-4">
                                            <BittsDropDownListGroup TValue="int?"
                                                                    PrependText="交通機関"
                                                                    PrependTextWidth="80"
                                                                    @bind-Value="_vm.GoTransportCode"
                                                                    Options="@_vm.TransportationOptions"
                                                                    PlaceholderText="選択してください"
                                                                    PlaceholderValue="null"
                                                                    IsRequired="true" />
                                        </div>
                                        <div class="col-auto mb-1">
                                            <a href="http://hqwiki01.nichia.local/bitts/index.php?MANUAL" target="_blank" rel="noopener noreferrer"
                                               class="btn btn-sm rounded-3 fw-semibold"
                                                               style="background:#eef2ff; color:#4f46e5; border:1px solid #c7d2fe; font-size:.78rem;"
                                                               title="交通機関の選び方について">
                                                                <i class="bi bi-question-circle-fill me-1"></i>交通機関の選び方
                                            </a>
                                        </div>
                                    </div>
                                </div>

                                <!-- 復路 -->
                                <div class="mb-2">
                                    <BittsFieldLabel LabelText="復路（帰着）" Icon="arrow-left-circle" IsRequired="true" />
                                    <div class="row g-2">
                                        <div class="col-md-6">
                                            <BittsDateTimeInputGroup @bind-DateValue="_vm.BackDate"
                                                                     @bind-HourValue="_vm.BackTime"
                                                                     @bind-MinuteValue="_vm.BackMinutes"
                                                                     IsRequired="true"
                                                                     ShowTime="true" />
                                        </div>
                                        <div class="col-md-4">
                                            <BittsDropDownListGroup TValue="int?"
                                                                    PrependText="交通機関"
                                                                    PrependTextWidth="80"
                                                                    @bind-Value="_vm.BackTransportCode"
                                                                    Options="@_vm.TransportationOptions"
                                                                    PlaceholderText="選択してください"
                                                                    PlaceholderValue="null"
                                                                    IsRequired="true" />
                                        </div>
                                    </div>
                                </div>

                                <!-- 赴任日 -->
                                <div class="mb-2 mt-3">
                                    <BittsFieldLabel LabelText="赴任日" Icon="calendar-check" IsRequired="true" />
                                    <div class="col-md-4">
                                        <BittsDateTimeInputGroup @bind-DateValue="_vm.AssignmentDate"
                                                                 IsRequired="true"
                                                                 ShowTime="false" />
                                    </div>
                                </div>

                                <!-- 前回一時帰国 -->
                                <div class="mb-2 mt-3">
                                    <BittsFieldLabel LabelText="前回一時帰国" Icon="calendar-range" IsRequired="true" />
                                    <div class="col-md-8">
                                        <BittsDateRangeGroup PrependText=""
                                                             PrependTextWidth="0"
                                                             @bind-StartDate="_vm.PreviousReturnStartDate"
                                                             @bind-EndDate="_vm.PreviousReturnEndDate"
                                                             IsRequired="true" />
                                    </div>
                                </div>
                            </div>
                        </div>

                    </BittsFormSection>

                    @* 車両利用セクション:  NEW*@
                    <BittsFormSection Title="車両利用" Icon="car-front" Compact="true">
                            <div class="mb-3">
                                <BittsFieldLabel LabelText="車両の使用" Icon="question-circle" />
                                <BittsRadioButtonGroup TValue="int?"
                                                       Name="vehicle-use"
                                                       GroupLabel=""
                                                       Options="@_vm.VehicleUseOptions"
                                                       SelectedValue="@_vm.VehicleUse"
                                                       SelectedValueChanged="@((v) => _vm.VehicleUse = v)"
                                                       IsInline="true" />
                            </div>

                            @if (_vm.VehicleUse == 1)
                            {
                                <div class="mb-0">
                                    <BittsFieldLabel LabelText="使用する車両の種類を選択してください（複数選択可）" Icon="check2-square" />
                                    <div class="d-flex flex-wrap gap-3 mt-1">
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" id="useCompanyCar" @bind="_vm.UseCompanyCar" />
                                            <label class="form-check-label" for="useCompanyCar">社有車</label>
                                        </div>
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" id="useRentalCar" @bind="_vm.UseRentalCar" />
                                            <label class="form-check-label" for="useRentalCar">レンタカー</label>
                                        </div>
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" id="usePrivateCar" @bind="_vm.UsePrivateCar" />
                                            <label class="form-check-label" for="usePrivateCar">私有車</label>
                                        </div>
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" id="usePickup" @bind="_vm.UsePickup" />
                                            <label class="form-check-label" for="usePickup">送迎（便乗）</label>
                                        </div>
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" id="useBicycle" @bind="_vm.UseBicycle" />
                                            <label class="form-check-label" for="useBicycle">自転車</label>
                                        </div>
                                    </div>
                                    @if (_vm.UsePrivateCar || _vm.UseBicycle || _vm.UsePickup)
                                    {
                                        <div class="mt-3 p-3 rounded-3" style="background:#fffbeb; border:1px solid #fcd34d;">
                                            <div class="form-check mb-0">
                                                <input class="form-check-input" type="checkbox" id="acknowledgePrivateUse"
                                                       @bind="_vm.AcknowledgePrivateUse" />
                                                <label class="form-check-label fw-semibold" for="acknowledgePrivateUse"
                                                       style="color:#92400e;">
                                                    自己都合で私有車・自転車等を使用することを申請し、承認を依頼します
                                                </label>
                                                <div style="color:#78350f; font-size:.78rem;" class="mt-1 ms-4">
                                                    <i class="bi bi-info-circle me-1"></i>チェックすることで上記内容に同意したものとみなされます。
                                                </div>
                                            </div>
                                        </div>
                                    }
                                </div>
                            }
                    </BittsFormSection>

                    <!-- 予定セクション -->
                    <BittsFormSection Title="予定" Icon="calendar-check" Compact="true">
                            <div class="row g-3 mb-3">
                                <div class="col-md-3">
                                    <BittsFieldLabel LabelText="日付（曜日）" Icon="calendar-range" IsRequired="true" />
                                    <BittsTextAreaGroup PrependText="" PrependTextWidth="0"
                                                        @bind-Value="_vm.DateWithDayOfWeek"
                                                        MaxLength="128" Rows="7" />
                                </div>
                                <div class="col-md-6">
                                    <BittsFieldLabel LabelText="主なスケジュール・面談者等（時刻は任意）" Icon="list-check" IsRequired="true" />
                                    <BittsTextAreaGroup PrependText="" PrependTextWidth="0"
                                                        @bind-Value="_vm.ScheduleAndInterviewer"
                                                        MaxLength="1024" Rows="7" ShowCharacterCount="true" />
                                </div>
                                <div class="col-md-3">
                                    <BittsFieldLabel LabelText="宿泊先(TEL)" Icon="telephone" IsRequired="true" />
                                    <BittsTextAreaGroup PrependText="" PrependTextWidth="0"
                                                        @bind-Value="_vm.LodgingTel"
                                                        MaxLength="128" Rows="7" />
                                </div>
                            </div>
                    </BittsFormSection>

                    <!-- 備考セクション -->
                    <BittsFormSection Title="備考" Icon="chat-left-text" Compact="true">
                            <div class="mb-0">
                                <BittsTextAreaGroup PrependText=""
                                                    PrependTextWidth="0"
                                                    @bind-Value="_vm.Comment"
                                                    MaxLength="256"
                                                    Rows="3"
                                                    ShowCharacterCount="true" />
                            </div>
                    </BittsFormSection>

                    <BittsFormSection Title="回覧フロー" Icon="diagram-3" Compact="true">
                            @if (_vm.CanRefreshCirculationFlow)
                            {
                                <div class="d-flex justify-content-end mb-2">
                                    <button type="button" class="btn btn-sm fw-semibold rounded-3 px-3"
                                            style="background:#f8faff; color:#4f46e5; border:1px solid #c7d2fe;"
                                            @onclick="OnRefreshFlowClick">
                                        <i class="bi bi-arrow-clockwise me-1"></i>回覧フローを最新にする
                                    </button>
                                </div>
                            }
                            <BittsEditCirculationDataGrid CirculationStepList="@_vm.CirculationStepList"
                                                          @bind-SearchString="_searchString"
                                                          SortBy="@_sortBy"
                                                          QuickFilter="@_quickFilter"
                                                          GetCirculator="@((p) => _vm.GetCirculator(p))"
                                                          ShowFilter="false"
                                                          ShowSort="false"
                                                          OnRowClick="@RowClicked"
                                                          OnRowRightClick="@RowRightClicked"
                                                          OnSelectedItemsChanged="@SelectedItemsChanged"
                                                          OnStartedEditingItem="@StartedEditingItem"
                                                          OnCanceledEditingItem="@CanceledEditingItem"
                                                          OnCommittedItemChanges="@CommittedItemChanges"
                                                          OnActiveChangedCallback="@OnActiveChangedInternal" />
                    </BittsFormSection>

                    @if (CanSaveAsDraft())
                    {
                        <!-- 保存ボタンエリア -->
                        <div class="mx-4 mt-4 mb-3 p-4 rounded-3"
                             style="background: linear-gradient(135deg, #f0f7ff 0%, #f5f0ff 100%); border: 1px solid #e0e7ff;">

                            <!-- ステップガイド -->
                            <div class="text-center mb-3" style="font-size:.82rem;">
                                <span class="badge rounded-pill px-2 py-1 me-1" style="background:#6366f1; color:#fff;">Step 1</span>
                                <span style="color:#6366f1; font-weight:600;">入力</span>
                                <i class="bi bi-chevron-right mx-1" style="color:#cbd5e1;"></i>
                                <span class="badge rounded-pill px-2 py-1 me-1" style="background:#e2e8f0; color:#64748b;">Step 2</span>
                                <span style="color:#94a3b8;">確認</span>
                                <i class="bi bi-chevron-right mx-1" style="color:#cbd5e1;"></i>
                                <span class="badge rounded-pill px-2 py-1 me-1" style="background:#e2e8f0; color:#64748b;">Step 3</span>
                                <span style="color:#94a3b8;">提出</span>
                            </div>

                            <!-- ボタン -->
                            <div class="d-flex justify-content-center gap-3 flex-wrap">
                                <BittsButton ButtonText="下書きを保存"
                                             Kind="BittsButton.ButtonKind.Save"
                                             Variant="BittsButton.ButtonVariant.Outlined"
                                             IsSubmit="true" />
                            </div>

                            <p class="text-center mt-3 mb-0" style="color:#64748b; font-size:.78rem;">
                                <i class="bi bi-info-circle me-1"></i>
                                下書きはいつでも編集できます。承認に回すには保存後、確認画面から「提出」を選んでください。
                            </p>
                        </div>
                    }
                    else
                    {
                        <!-- 編集不可案内 -->
                        <div class="mx-4 mb-4 rounded-3 p-3"
                             style="background:#fffbeb; border:1px solid #fcd34d;">
                            <div class="d-flex align-items-start gap-3">
                                <i class="bi bi-lock-fill flex-shrink-0" style="color:#f59e0b; font-size:1.3rem; margin-top:2px;"></i>
                                <div class="flex-grow-1">
                                    <div class="fw-bold mb-1" style="color:#92400e;">編集できません</div>
                                    <div style="color:#78350f; font-size:.85rem;" class="mb-2">
                                        この申請は承認依頼済みのため編集できません。内容の確認は詳細画面から行えます。
                                    </div>
                                </div>
                            </div>
                        </div>
                    }
                    </div><!-- /px-4 pb-4 -->
                    </EditForm>
                    </div><!-- /メインコンテンツカード -->
                #if DEBUG
                <div class="position-fixed bottom-0 start-0 m-3" style="z-index:1050; opacity:.85;">
                    <button type="button" class="btn btn-sm btn-dark rounded-pill shadow px-3"
                            @onclick="OnFillTestDataClick">
                        🧪 テストデータ
                    </button>
                </div>
                #endif
            </div>
        </div>
    </div>
</div>

@* 過去申請照会用モーダル *@
@if (_showPastApplicationModal)
{
    <PastApplicationSelectModal DocumentType="@DocumentType"
                                OnApplicationSelected="@OnPastApplicationSelected"
                                OnCancel="@OnPastApplicationModalCancel" />
}

@* 右下固定のチャットボットアイコン *@
<BittsChatBotIcon />

@code {

    /// <summary>
    /// 文書タイプ
    /// </summary>
    [Parameter]
    public DocumentTypeCodeConst DocumentType { get; set; }

    /// <summary>
    /// 申請番号
    /// </summary>
    [Parameter]
    public long? ApplicationNo { get; set; }

    /// <summary>
    /// 本画面の動作モード
    /// </summary>
    [Parameter]
    public ApplicationModeConst ApplicationMode { get; set; }

    [CascadingParameter]
    private ToastService ToastService { get; init; } = null!;

    /// <summary>
    /// 特殊なエラーがある場合のメッセージ一覧
    /// </summary>
    private List<string> _validateInputErrorList = new();

    /// <summary>
    /// エラーメッセージ
    /// </summary>
    private string _errorMessage = string.Empty;
    /// <summary>
    /// 成功時のメッセージ
    /// </summary>
    private string _successMessage = string.Empty;

    // 過去申請選択モーダルの表示フラグ
    private bool _showPastApplicationModal = false;

    //画面のライフサイクル
    /// <summary>
    /// コンポーネントの初期化時に呼び出されます
    /// </summary>
    protected override async Task OnInitializedAsync()
    {
        await base.OnInitializedAsync();

        // プリレンダリングでもWebAssemblyでもローディング表示
        if (!OperatingSystem.IsBrowser())
        {
            BittsLoadingService.Show("ロード中");
        }

    }

    /// <summary>
    /// パラメータが設定された後に呼び出されます
    /// </summary>
    protected override async Task OnParametersSetAsync()
    {
        await base.OnParametersSetAsync();

        if (!OperatingSystem.IsBrowser())
        {
            return;
        }

        BittsLoadingService.Show("データ取得中");

        // ViewModelの初期化
        await _vm.InitializeAsync(DocumentType, ApplicationNo, ApplicationMode);

    }

    /// <summary>
    /// レンダリング後に呼び出されます
    /// </summary>
    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        await base.OnAfterRenderAsync(firstRender);

        if (firstRender)
        {
            StateHasChanged();
            await JSRuntime.InvokeVoidAsync("eval", "document.getElementById('top')?.scrollIntoView({ behavior: 'smooth' })");
            await Task.Yield();
            await Task.Delay(1000);
            BittsLoadingService.Hide();
        }
    }

    /// <summary>
    /// コンポーネント破棄時の処理
    /// </summary>
    public void Dispose()
    {
    }


    /// <summary>
    /// フォームチェックがOKだった場合の処理（スタブ）
    /// </summary>
    private async Task OnValidSubmit()
    {
        try
        {
            var confirmed = await DialogService.ShowConfirmationAsync(
                title: "保存確認",
                message: "この申請書を保存してもよろしいですか？",
                buttons: DialogButtons.YesNo
            );

            if (confirmed == Services.DialogResult.No)
            {
                return;
            }

            BittsLoadingService.Show("保存中");

            _successMessage = string.Empty;
            _errorMessage = string.Empty;

            _validateInputErrorList.Clear();
            _validateInputErrorList = _vm.ValidateInputFields();
            if (_validateInputErrorList.Any())
            {
                await ScrollToValidationSummary();
                return;
            }

            var applicationNo = await _vm.SaveAsync();

            BittsLoadingService.Hide();

            await ToastService.NotifyAsync("通知", $@"登録完了しました。確認画面へ遷移します");
            await Task.Delay(1000); // トーストが表示されるまで少し待機

            // 詳細画面へ遷移（トップを指定して、画面の先頭を表示させる）
            NavigationManager.NavigateTo(
                $"/business-trip/{((DocumentTypeCodeConst)_vm.DocumentTypeCode).GetUrlSegment()}/application/{_vm.DocumentTypeCode}/{applicationNo}/detail#top");
        }
        catch (InvalidOperationException ex)
        {
            _errorMessage = ex.Message;
            await ScrollToMessageSummary();
            BittsLoadingService.Hide();
        }
        catch (HttpRequestException ex)
        {
            _errorMessage = $"通信エラーが発生しました: {ex.Message}";
            await ScrollToMessageSummary();
            BittsLoadingService.Hide();
        }
        catch (Exception ex)
        {
            _errorMessage = $"保存中に予期しないエラーが発生しました: {ex.Message}";
            await ScrollToMessageSummary();
            BittsLoadingService.Hide();
        }
    }

    /// <summary>
    /// フォームチェックがNGだった場合の処理
    /// </summary>
    private async Task OnInvalidSubmit()
    {
        await ScrollToValidationSummary();
    }

    /// <summary>
    /// 参照作成ボタンがクリックされた
    /// </summary>
    private void OnCreateReferenceClick()
    {
        _showPastApplicationModal = true;
    }

    /// <summary>
    /// 過去申請が選択された
    /// </summary>
    private void OnPastApplicationSelected(long applicationNo)
    {
        var urlSegment = DocumentType.GetUrlSegment();
        NavigationManager.NavigateTo(
            $"/business-trip/{urlSegment}/application/{(int)DocumentType}/{applicationNo}/refcreate");
    }

    /// <summary>
    /// 過去申請選択モーダルがキャンセルされた
    /// </summary>
    private void OnPastApplicationModalCancel()
    {
        _showPastApplicationModal = false;
    }

    /// <summary>
    /// 有効/無効チェックボックスが変更された
    /// </summary>
    private void OnActiveChanged(CirculationStepVM item, ChangeEventArgs e)
    {
        bool isChecked = (bool)(e.Value ?? false);
        item.NotAvailableFlag = isChecked;
        _events.Insert(0, $"Event = ActiveChanged, Item = {item.CirculatorEmployeeCode}, Active = {isChecked}");
    }

    /// <summary>
    /// 帰国者行追加ボタンがクリックされた
    /// </summary>
    private void OnAddReturneeClick()
    {
        _vm.AddReturnee();
        StateHasChanged();
    }

    /// <summary>
    /// 回覧フローを最新にするボタンがクリックされた
    /// </summary>
    private async Task OnRefreshFlowClick()
    {
        _errorMessage = string.Empty;
        _successMessage = string.Empty;

        BittsLoadingService.Show("回覧フローを更新中");

        try
        {
            await _vm.RefreshCirculationFlowAsync();
            _successMessage = "回覧フローを最新の状態に更新しました。";
            StateHasChanged();
        }
        catch (InvalidOperationException ex)
        {
            _errorMessage = ex.Message;
            await ScrollToMessageSummary();
        }
        catch (Exception ex)
        {
            _errorMessage = $"回覧フローの更新中にエラーが発生しました。\n詳細: {ex.Message}";
            await ScrollToMessageSummary();
        }
        finally
        {
            BittsLoadingService.Hide();
        }
    }

    /// <summary>
    /// 出張者が変更された
    /// </summary>
    private async Task ChangeGoEmployee(string goEmployeeCd)
    {
        try
        {
            _errorMessage = string.Empty;
            if (!string.IsNullOrEmpty(goEmployeeCd))
                await _vm.ChangeGoemployeeAsync(goEmployeeCd);
            StateHasChanged();
        }
        catch (Exception ex)
        {
            _errorMessage = $"出張者の変更中にエラーが発生しました。\n詳細: {ex.Message}";
            await ScrollToMessageSummary();
        }
    }

    /// <summary>
    /// 申請部署が変更された
    /// </summary>
    private async Task ChangeApplicantSectionName(string applicantSectionName)
    {
        await _vm.ChangeApplicantSectionNameAsync(applicantSectionName);
    }

    /// <summary>
    /// 有効/無効チェックボックスが変更された（内部処理用）
    /// </summary>
    private void OnActiveChangedInternal((CirculationStepVM Item, bool IsChecked) args)
    {
    }

    /// <summary>
    /// ValidationSummaryまでスクロール
    /// </summary>
    private async Task ScrollToValidationSummary()
    {
        try
        {
            await Task.Delay(1000);
            var currentUri = NavigationManager.Uri.Split('#')[0];
            var targetUri = $"{currentUri}#validation-summary";
            NavigationManager.NavigateTo(targetUri, forceLoad: false);
        }
        catch (Exception)
        {
        }
    }

    /// <summary>
    /// MessageSummaryまでスクロール
    /// </summary>
    private async Task ScrollToMessageSummary()
    {
        try
        {
            await Task.Delay(1000);
            var currentUri = NavigationManager.Uri.Split('#')[0];
            var targetUri = $"{currentUri}#message-summary";
            NavigationManager.NavigateTo(targetUri, forceLoad: false);
        }
        catch (Exception)
        {
        }
    }


    //クイックフィルター用の検索文字列
    private string _searchString = string.Empty;
    //DataGridのイベントログ
    private List<string> _events = new();

    /// <summary>
    /// 特殊ソートのデリゲード
    /// </summary>
    private Func<CirculationStepVM, object> _sortBy => x =>
    {
        return x.CirculatorEmployeeName?.Length ?? 0;
    };

    /// <summary>
    /// クイックフィルター用のデリゲード
    /// </summary>
    private Func<CirculationStepVM, bool> _quickFilter => x =>
        {
            if (string.IsNullOrWhiteSpace(_searchString))
                return true;

            if (x.CirculatorEmployeeCode.Contains(_searchString, StringComparison.OrdinalIgnoreCase))
                return true;

            if (x.CirculatorEmployeeName != null && x.CirculatorEmployeeName.Contains(_searchString, StringComparison.OrdinalIgnoreCase))
                return true;

            return false;
        };


    // DataGridのイベント

    void RowClicked(DataGridRowClickEventArgs<CirculationStepVM> args)
    {
        _events.Insert(0, $"Event = RowClick, Index = {args.RowIndex}, Data = {System.Text.Json.JsonSerializer.Serialize(args.Item)}");
    }

    void RowRightClicked(DataGridRowClickEventArgs<CirculationStepVM> args)
    {
        _events.Insert(0, $"Event = RowRightClick, Index = {args.RowIndex}, Data = {System.Text.Json.JsonSerializer.Serialize(args.Item)}");
    }

    void SelectedItemsChanged(HashSet<CirculationStepVM> items)
    {
        _events.Insert(0, $"Event = SelectedItemsChanged, Data = {System.Text.Json.JsonSerializer.Serialize(items)}");
    }

    void StartedEditingItem(CirculationStepVM item)
    {
        _events.Insert(0, $"Event = StartedEditingItem, Data = {System.Text.Json.JsonSerializer.Serialize(item)}");
    }

    void CanceledEditingItem(CirculationStepVM item)
    {
        _events.Insert(0, $"Event = CanceledEditingItem, Data = {System.Text.Json.JsonSerializer.Serialize(item)}");
    }

    void CommittedItemChanges(CirculationStepVM item)
    {
        _events.Insert(0, $"Event = CommittedItemChanges, Data = {System.Text.Json.JsonSerializer.Serialize(item)}");
    }


#if DEBUG
    /// <summary>
    /// テストデータ投入ボタンがクリックされた（開発モード専用）
    /// </summary>
    private async Task OnFillTestDataClick()
    {
        _vm.SetTestData();
        StateHasChanged();
        await Task.CompletedTask;
    }
#endif

    /// <summary>
    /// 下書き保存ボタンを表示するかどうかを判定します。
    /// </summary>
    private bool CanSaveAsDraft()
    {
        // 新規作成の場合は常に保存可能
        if (!ApplicationNo.HasValue)
            return true;

        var currentUserCode = _vm.LoginUser?.EmployeeCode?.Trim();

        // ① 経理権限ユーザー：取消・削除されていなければ編集可
        if (_vm.LoginUser?.HasAccountingPrivilege == true
            && _vm.CanceledFlag == 0
            && _vm.VoidFlag == 0)
        {
            return true;
        }

        // ② 通常ユーザー：作成中状態かつ作成者・出張者・申請者のいずれか
        if (_vm.ApplicationStatus != (int)ApplicationStatusConst.Draft)
            return false;

        if (currentUserCode == null)
            return true;

        var isCreator = _vm.CreatorEmployeeCode?.Trim() == currentUserCode;
        var isGoEmployee = _vm.GoEmployeeCode?.Trim() == currentUserCode;

        return isCreator || isGoEmployee;
    }
}

# HelloAssoApiV5CommonModelsStatisticsRefundOperationLightModel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The refund operation identifier. | [optional]
**amount** | **int** | The amount for this refund, excluding tip and insurance. | [optional]
**amount_tip** | **int** | The amount tip for this refund. | [optional]
**amount_insurance** | **int** | Cancellation insurance amount refunded in cents (0 if none). | [optional]
**status** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsEnumsOperationState**](HelloAssoApiV5CommonModelsEnumsOperationState.md) |  | [optional]
**meta** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsCommonMetaModel**](HelloAssoApiV5CommonModelsCommonMetaModel.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

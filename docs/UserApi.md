# \UserApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_recent_matches**](UserApi.md#get_recent_matches) | **GET** /api/public/user/{id}/matches | Get recent matches for a user
[**get_user**](UserApi.md#get_user) | **GET** /api/public/user/{id} | Get a user by their id
[**get_user_by_steam_id**](UserApi.md#get_user_by_steam_id) | **GET** /api/public/user/steam/{steam_id} | Get a user by their steam_id



## get_recent_matches

> models::UserMatchesResponse get_recent_matches(id)
Get recent matches for a user

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id of the user | [required] |

### Return type

[**models::UserMatchesResponse**](UserMatchesResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_user

> models::UserResponse get_user(id)
Get a user by their id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id of the user | [required] |

### Return type

[**models::UserResponse**](UserResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_user_by_steam_id

> models::UserResponse get_user_by_steam_id(steam_id)
Get a user by their steam_id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**steam_id** | **String** | The steam_id of the user | [required] |

### Return type

[**models::UserResponse**](UserResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


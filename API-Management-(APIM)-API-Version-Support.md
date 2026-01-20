By default, we support the **latest non-preview** version of the Azure API Management (APIM) ARM API.

### Overriding the Default Version

Publishers can override the default API version if they need to use fields that are only available in **newer or preview** versions of the APIM API.

This can be done in two ways:

1. **Set the API version explicitly**
   - Configure the `ARM_API_VERSION` value in the publisher’s configuration.

2. **Use publisher overrides**
   - Pass the additional or newer fields using the publisher override mechanism.

> ⚠️ **Note:** Using preview API versions may introduce breaking changes or unsupported behavior. Proceed with caution and validate compatibility before publishing.
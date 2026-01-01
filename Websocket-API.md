Bedrock Voice Chat supports a Websocket API that can be used to toggle the mute and recording state of the app from external applications.

> The Websocket API is available in [0.0.1-beta2](https://github.com/Alaydriem/bedrock-voice-chat/releases/tag/0.0.1-beta2)+

### AsyncAPI Docs

```yaml
asyncapi: 3.0.0
channels:
  root:
    address: /
    messages:
      command:
        $ref: '#/components/messages/Command'
      error:
        $ref: '#/components/messages/ErrorResponse'
      success:
        $ref: '#/components/messages/SuccessResponse'
components:
  messages:
    Command:
      contentType: application/json
      description: Tagged union of all available commands (ping, mute, record)
      name: Command
      payload:
        $schema: https://json-schema.org/draft/2020-12/schema
        description: Base command structure with action discriminator
        oneOf:
        - description: Health check command - returns pong response
          properties:
            action:
              const: ping
              type: string
          required:
          - action
          type: object
        - description: Toggle mute for input or output device - returns current mute status
          properties:
            action:
              const: mute
              type: string
            device:
              $ref: '#/components/schemas/DeviceType'
          required:
          - action
          - device
          type: object
        - description: Toggle recording on/off - returns current recording status
          properties:
            action:
              const: record
              type: string
          required:
          - action
          type: object
        title: Command
      summary: Commands that can be sent to the WebSocket server
      title: WebSocket Command
    ErrorResponse:
      contentType: application/json
      description: Contains success flag (false) and error message
      name: ErrorResponse
      payload:
        $schema: https://json-schema.org/draft/2020-12/schema
        description: Error response wrapper
        properties:
          error:
            type: string
          success:
            type: boolean
        required:
        - success
        - error
        title: ErrorResponse
        type: object
      summary: Response sent when command fails
      title: Error Response
    SuccessResponse:
      contentType: application/json
      description: Contains success flag and command-specific data
      name: SuccessResponse
      payload:
        $schema: https://json-schema.org/draft/2020-12/schema
        description: Success response wrapper
        properties:
          data:
            $ref: '#/components/schemas/ResponseData'
          success:
            type: boolean
        required:
        - success
        - data
        title: SuccessResponse
        type: object
      summary: Response sent when command succeeds
      title: Success Response
  schemas:
    DeviceType:
      description: Device type for mute commands
      oneOf:
      - const: input
        description: Input device (microphone)
        type: string
      - const: output
        description: Output device (speaker/headphones)
        type: string
    MuteData:
      properties:
        device:
          type: string
        muted:
          type: boolean
      required:
      - device
      - muted
      type: object
    PongData:
      properties:
        pong:
          type: boolean
      required:
      - pong
      type: object
    RecordData:
      properties:
        recording:
          type: boolean
      required:
      - recording
      type: object
    ResponseData:
      anyOf:
      - $ref: '#/components/schemas/PongData'
        description: Ping response
      - $ref: '#/components/schemas/MuteData'
        description: Mute response with status
      - $ref: '#/components/schemas/RecordData'
        description: Recording response with status
      description: Response data variants
info:
  description: WebSocket API for controlling Bedrock Voice Chat client via Stream Deck and other integrations
  title: BVC WebSocket API
  version: 1.0.0
servers:
  production:
    description: Local WebSocket server
    host: localhost:9595
    protocol: ws
```
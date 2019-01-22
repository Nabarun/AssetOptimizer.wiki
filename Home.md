Welcome to the AssetOptimizer wiki!

Stepfunctions !


`> {`
`>   "Comment": "Pdf to Jpg conversion",`
`>   "StartAt": "ReadFileMetadata",`
`>   "Version": "1.0",`
`>   "TimeoutSeconds": 10,`
`>   "States": {`
`>     "ReadFileMetadata": {`
`>       "Type": "Task",`
`>       "Resource": "arn:aws:lambda:us-east-1:941455855552:function:ao-readfilemetadata",`
`>       "ResultPath": "$.result",`
`>       "Next": "ValidateAndStoreMetadata"`
`>     },`
`>     "ValidateAndStoreMetadata": {`
`>       "Type": "Task",`
`>       "Resource": "arn:aws:lambda:us-east-1:941455855552:function:ao-validateandstoremetadata",`
`>       "ResultPath": "$.event",`
`>       "Next": "GetPresignedUrlForUpload"`
`>     },`
`>     "GetPresignedUrlForUpload": {`
`>       "Type": "Task",`
`>       "Resource": "arn:aws:lambda:us-east-1:941455855552:function:ao-getpresignedurl",`
`>       "ResultPath": "$.event",`
`>       "Next": "UploadFileToS3"`
`>     },`
`>     "UploadFileToS3":{`
`>       "Type":"Task",`
`>       "Resource": "arn:aws:lambda:us-east-1:941455855552:function:ao-uploadfiletos3",`
`>       "ResultPath": "$.event",`
`>       "Next":"VerifyFileType"`
`>     },`
`>     "VerifyFileType":{`
`>       "Type":"Choice",`
`>       "Choices": [`
`>         {`
`>             "Variable": "$.inputFileType",`
`>             "StringEquals": "jpg",`
`>             "Next": "ImageConversion"`
`>         },`
`>         {`
`>           "Variable": "$.inputFileType",`
`>             "StringEquals": "pdf",`
`>             "Next": "PdfConversion"`
`>         },`
`>         {`
`>           "Variable": "$.inputFileType",`
`>             "StringEquals": "doc",`
`>             "Next": "Doc_to_Pdf"`
`>         }`
`>       ]`
`>     },`
`>     "ImageConversion": {`
`>       "Type": "Parallel",`
`>       "End": true,`
`>       "Branches": [`
`>         {`
`>           "StartAt": "Image_to_Thumb240",`
`>           "States": {`
`>             "Image_to_Thumb240":{`
`>               "Type": "Pass",`
`>               "Result": "Pass",`
`>               "Next": "ValidateSmallThumbnail"`
`>             },`
`>              "ValidateSmallThumbnail": {`
`>                 "Type": "Pass",`
`>                 "Result": "Pass",`
`>                 "End": true`
`>               }`
`>           }`
`>         },{`
`>           "StartAt": "Image_to_Thumb480",`
`>           "States": {`
`>             "Image_to_Thumb480":{`
`>               "Type": "Pass",`
`>               "Result": "Pass",`
`>               "Next": "ValidateThumbnail"`
`>             },`
`>             "ValidateThumbnail": {`
`>                 "Type": "Pass",`
`>                 "Result": "Pass",`
`>                 "End": true`
`>               }`
`>           }`
`>         },{`
`>           "StartAt": "Image_to_Thumb720",`
`>           "States": {`
`>             "Image_to_Thumb720":{`
`>               "Type": "Pass",`
`>               "Result": "Pass",`
`>               "Next": "ValidateBigThumbnail"`
`>             },`
`>             "ValidateBigThumbnail": {`
`>                 "Type": "Pass",`
`>                 "Result": "Pass",`
`>                 "End": true`
`>               }`
`>           }`
`>         }`
`>       ]`
`>     },`
`>     "PdfConversion": {`
`>       "Type": "Choice",`
`>       "Choices": [`
`>         {`
`>             "Variable": "$.outputFileType",`
`>             "StringEquals": "svg",`
`>             "Next": "Pdf_to_Svg"`
`>         },`
`>         {`
`>           "Variable": "$.outputFileType",`
`>             "StringEquals": "jpg",`
`>             "Next": "Pdf_to_Jpg"`
`>         }`
`>         ]`
`>     },`
`>     "Pdf_to_Svg": {`
`>       "Type": "Pass",`
`>       "Result":"Pass",`
`>       "Next": "ValidateSvg"`
`>     },`
`>     "Pdf_to_Jpg": {`
`>       "Type": "Pass",`
`>       "Result":"Pass",`
`>       "Next": "ValidateJpg"`
`>     },`
`>     "Doc_to_Pdf": {`
`>       "Type": "Pass",`
`>       "Result": "Pass",`
`>       "Next": "ValidatePdf"`
`>     },`
`>     "ValidateSvg": {`
`>       "Type": "Pass",`
`>       "Result": "Pass",`
`>       "Next": "ImageConversion"`
`>     },`
`>     "ValidateJpg": {`
`>       "Type": "Pass",`
`>       "Result": "Pass",`
`>       "Next": "ImageConversion"`
`>     },`
`>     "ValidatePdf": {`
`>       "Type": "Pass",`
`>       "Result": "Pass",`
`>       "Next": "PdfConversion"`
`>     }`
`>   }`
`> }`

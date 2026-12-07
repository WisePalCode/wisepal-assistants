# Repository guidelines

## Content handling and code review

- Get explicit approval from a human developer before adding or expanding discretionary masking, redaction, content rewriting, or content-based blocking. Explain what would be hidden, changed, or blocked, where it would happen, and why. Preserve existing approved protections and access controls.
- Review every PR for these changes and scrutinize them especially when Claude authored or co-authored any commit. Check logs, backoffice UI, stored records, and outbound messages for information being hidden or altered, or valid workflows being blocked, including through shared helpers, defaults, or dependencies.
- Flag unapproved restrictions and concrete regressions. Identify what information or workflow is affected and give a valid input that would be caught when possible. For example, a 16-digit provider account number must still reach the customer by SMS when it merely resembles a credit card number.


From an application developer's perspective, the `Content Fabric` is a backend that can serve large form content. Both content representations and content access are programmable.

Here is the typical development flow:

1. Implement the special functions does content need to provide (write the content `bitcode`)

Pick from existing content types such as "A/V master", write your own, or most commonly - modify an existing content type such as "A/V master" to enhance it with the behaviors you need.

2. Deploy your `bitcode` to the fabric as a new `content type`

3. Implement the special access control and commercial features (write the `smart contract`)

4. Deploy the smart contract to the fabric's dedicated Ethereum blockchain

5. Create a `Content Library` - specify the `content type` and `smart contract` to be used for its content

6. Publish content

7. Implement the client application


![Dev Flow Overview](https://raw.githubusercontent.com/wiki/eluv-io/calhacks/img/Dev%20Flow%20Overview.svg)


`
function partsSums(ls) {
    let arrSumParts = []
    const tempArr = [...ls]
    arrSumParts = ls.map((i) => {
        i = tempArr.reduce((prev, cur) => {return(prev + cur)})
        tempArr.splice(0,1)
        return i
    })
    arrSumParts.push(0)
    return arrSumParts
}`

The above represents my solution to Javascript Sums Of Parts problem on Kata. Every time I run it this error quoted below comes on.

"Our servers are configured to only allow a certain amount of time for your code to execute. In rare cases the server may be taking on too much work and simply wasn't able to run your code efficiently enough. Most of the time though this issue is caused by inefficient algorithms. If you see this error multiple times you should try to optimize your code further."

How more efficient can it get? Is it a Javascript language limitation?

PS: I wrote out two other solutions using slightly different techniques and I got the same error as above.
PS: The unit tests all checked for all 3 solutions
PS: I ran all 3 pieces on my local machine and the above code all ran the fastest
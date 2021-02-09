# Vector 

The Vector API within Ships Core is designed to be easy to adapt and use. It is not limited to XYZ, however the Vector API supports the XZ combo as well as the XYZ. 

## Where is the Vector API used with Ships Core?

The Vector API is used in many parts of Ships Core, from the location of blocks, to the location of entities, to the velocity of entities and even chunk positions. 

## Example of use

`Vector3<Double> threeDVector = Vector3.valueOf(1.0, 4.3, 5.0); //holds 3 double values in XYZ`
`Vector3<Integer> threeIVector = Vector3.valueOf(1, 4, 5); //holds 3 integer values in XYZ`
`Vector2<Double> twoDVector = Vector2.valueOf(1.0, 5.1); //holds 2 double values in XZ`

# Position

Now you understand the basics of Vectors we can move onto the main reason for Vectors which is Positions. 

Currently there are two main types of Positions. ExactPositions and BlockPositions, however later there will be asynced versions of both of these (some functions on the synced versions can only be used on the main thread, the async versions remove these functions. 

## Base Position

The base position class is the common class which allows you to do pretty much anything that you would want to do with a position including changing the block at the position, getting the Vector for distance checking, etc. 

### Example of use

#### Checking distance between two positions

`Position<Double> position1;`
`Position<Double> position2;`
`float distance = position1.getPostion().distance(position2.getPosition())`

#### Getting the TileEntity at the position

`Position<Double> position;`
`Optional<TileEntity<?>> opTileEntity = position.getTileEntity()`

## BlockPosition

Block position is used for, you guessed it, the Position of Blocks. Within Bukkit and Sponge this is equivalent to Block and Location respectivly. This means that the position will always be a `Position<Integer>` at heart as blocks can only have whole numbers as their position. xcv

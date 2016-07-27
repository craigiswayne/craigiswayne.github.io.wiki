#TODO check if too many files then increase by a 1.5 every time;
file=Edcon_Postilion-debug.log;
MAX_NUMBER_OF_LINES=160000;
filename=$(basename "$file");
extension="${filename##*.}"
filename="${filename%.*}"
PARTS_DESTINATION=$filename"_parts";
rm -rf $PARTS_DESTINATION;
mkdir -p $PARTS_DESTINATION;
split -l $MAX_NUMBER_OF_LINES $file $PARTS_DESTINATION/$filename_part_;
PARTS_CREATED=$(ls -1 $PARTS_DESTINATION | wc -l);
echo $PARTS_CREATED" parts created";

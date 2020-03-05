# Comparative analysis of the models

From a [previous analysis](https://github.com/stalker314314/dlib-cnn-face-detection-analysis) of [Branko Kokanovic](https://github.com/stalker314314) we know that there are some linearity between the area of the images and memory consumption of CNN models, so we take as reference the area of the image.

## Procedure followed here:

0. Have an instance of nextcloud with this application working. Install [Netdata](https://github.com/netdata/netdata/) to obtain statistics of your installation. Install [jq](https://github.com/stedolan/jq) to parse the Json answers and GNU [bc](https://www.gnu.org/software/bc/) to perform some basic calculations.
1. We create a new user to the Nexcloud instance. For example only 'user'.
2. Upload some images with faces to analyze. For this analysis 274 images of _The Big Bang Theory_.. :wink: 
3. Turn off all services that consume PHP (Apache, nginx, php-fpm). Sorry, but that makes a difference of 500mb. :sweat_smile: I.e: `sudo systemctl stop httpd php-fm`
4. Install the model that want to analyze. `sudo -u apache php occ face:setup --model 2`
5. Run the background task to analyze the photos also controlling the time consumed. `time sudo -u apache php occ face:background_job -u user`
6. Meanwhile observe the memory consumption in Netdata. Don't worry, we actually automate it. :sweat_smile: 
7. Get the statistics of the background task.`sudo -u apache php occ face:stats -u user`

**Finally:**

* The number of faces found (This should be the important data.) You obtained it from the statistics of the background task.
* The maximum memory consumption was obtained with the naked eye with Netdata.
* The average time consumed by each image is obtained by dividing in total time consumption by the amount of images.

Well. As it can take a long time, and I admit that it is not so easy, we do everything automatically. :sweat_smile:

## Automated analysis

```
[matias@nube nextcloud]$ cat test-facerecognition.sh 
#!/usr/bin/env bash
NETDATAHOST='http://localhost:19999'
NCUSER='user'

MINMODEL='3'
MAXMODEL='3'

MINSIDE='400'
MAXSIDE='1300'
DELTASIDE='100'

for ((i=${MINMODEL} ; i <= ${MAXMODEL} ; i++)); do

	php occ face:setup --model ${i}

	OUTPUTFILE="model-${i}.csv"
	echo "AREA,AVGTIME,MAXMEMORY,FACES,PERSONS" > ${OUTPUTFILE}

	for ((j=${MINSIDE} ; j <= ${MAXSIDE} ; j+=${DELTASIDE})); do
		let area=$((j ** 2))

		php occ face:reset --all -u ${NCUSER}

		AFTER=$(date +%s)
		php occ face:background_job -u ${NCUSER} --max_image_area ${area}
		BEFORE=$(date +%s)

		MAXMEMORY=$(curl -s "${NETDATAHOST}/api/v1/data?chart=apps.mem&before=${BEFORE}&after=${AFTER}&dimensions=php" | jq '.data[][1]' | sort -Vr | head -n1)

		php occ face:background_job -u ${NCUSER}

		ALLTIME=$((${BEFORE}-${AFTER}))
		IMAGES=$(php occ face:stats --json -u ${NCUSER} | jq '.[].images')
		FACES=$(php occ face:stats --json -u ${NCUSER} | jq '.[].faces')
		PERSONS=$(php occ face:stats --json -u ${NCUSER} | jq '.[].persons')
		AVGTIME=$(echo "scale=3; ${ALLTIME}/${IMAGES}" | bc -l)

		echo "${area},${AVGTIME},${MAXMEMORY},${FACES},${PERSONS}" >> ${OUTPUTFILE}

		sleep 1
	done
done
```
### Run as:
`sudo -u apache bash test-facerecognition.sh`

### Result:

It results in 3 csv files with the main statistics, which we share here:

```
[matias@nube nextcloud]$ cat model-1.csv 
AREA,AVGTIME,MAXMEMORY,FACES,PERSONS
160000,2.905,793.3242,599,338
250000,4.412,1135.3633,779,445
360000,6.135,1536.0508,889,454
490000,8.226,2037.832,955,492
640000,10.992,2622.656,965,497
810000,13.832,3275.984,975,484
1000000,17.018,3979.73,975,473
1210000,20.427,4752.957,988,498
1440000,24.284,5628.828,988,502
1690000,28.518,6522.82,988,503

[matias@nube nextcloud]$ cat model-3.csv 
AREA,AVGTIME,MAXMEMORY,FACES,PERSONS
160000,3.021,112.94141,144,84
250000,4.091,122.96875,273,117
360000,5.543,101.48047,384,166
490000,7.175,130.17188,458,192
640000,9.124,116.25781,537,210
810000,11.288,119.52344,598,235
1000000,13.594,118.92969,647,266
1210000,16.394,116.90625,684,272
1440000,18.799,120.18359,696,286
1690000,16.901,116.23828,710,290
```

### Contextualizing result

The idea is to compare the models, so have to compare the same columns.

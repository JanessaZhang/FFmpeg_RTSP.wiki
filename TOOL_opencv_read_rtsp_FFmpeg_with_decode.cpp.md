#include <iostream>
#include <string>
#include <opencv2/core/core.hpp>
#include <opencv2/highgui/highgui.hpp>
#include <opencv2/imgproc/imgproc.hpp>
#include <time.h>

extern "C"
{
#include </usr/include/x86_64-linux-gnu/libavformat/avformat.h>
#include </usr/include/x86_64-linux-gnu/libavcodec/avcodec.h>
#include </usr/include/x86_64-linux-gnu/libswscale/swscale.h>
#include </usr/include/x86_64-linux-gnu/libavdevice/avdevice.h>

#include </usr/include/x86_64-linux-gnu/libavutil/imgutils.h>
#include </usr/include/x86_64-linux-gnu/libavutil/opt.h>
#include </usr/include/x86_64-linux-gnu/libavutil/mathematics.h>
#include </usr/include/x86_64-linux-gnu/libavutil/samplefmt.h>
}

class myVideoCapture
{
public:
    explicit myVideoCapture(const std::string &filename);
    ~myVideoCapture();
    bool isOpened() { return _isOpened; };
    myVideoCapture &operator>>(cv::Mat &image);

private:
    myVideoCapture(){};
    bool open(const std::string &filename);
    bool read(cv::Mat &image);
    void release();

private:
    mutable bool _isOpened{false};

    AVCodec *_codec{NULL};
    AVCodecContext *_ctx{NULL};
    AVCodecParameters *_origin_par{NULL};
    AVFrame *_fr{NULL};
    AVFrame *_frBGR{NULL};
    AVPacket *_pkt{NULL};
    AVFormatContext *_fmt_ctx{NULL};
    struct SwsContext *_img_convert_ctx{NULL};
    uint8_t *_out_buffer{NULL};
    int _size{-1};
    int _video_stream{-1};
};

myVideoCapture::myVideoCapture(const std::string &filename)
{
    _isOpened = open(filename);
};

myVideoCapture::~myVideoCapture()
{
    release();
}

bool myVideoCapture::open(const std::string &filename)
{
	av_register_all();
    AVDictionary *options = NULL;
    av_dict_set(&options, "buffer_size", "1024000", 0); //设置缓存大小,1080p可将值跳到最大
    av_dict_set(&options, "rtsp_transport", "tcp", 0);  //以tcp的方式打开,
    av_dict_set(&options, "stimeout", "5000000", 0);    //设置超时断开链接时间，单位us
    av_dict_set(&options, "max_delay", "500000", 0);    //设置最大时延
    // int result = avformat_open_input(&_fmt_ctx, filename.c_str(), NULL, &options);
    int result = avformat_open_input(&_fmt_ctx, filename.c_str(), NULL, NULL);

    std::cout<<"result  "<<result<<std::endl;
    if (result < 0)
    {
        av_log(NULL, AV_LOG_ERROR, "Can't open file\n");
        return false;
    }

    result = avformat_find_stream_info(_fmt_ctx, NULL);
    if (result < 0)
    {
        av_log(NULL, AV_LOG_ERROR, "Can't get stream info\n");
        return false;
    }

    _video_stream = av_find_best_stream(_fmt_ctx, AVMEDIA_TYPE_VIDEO, -1, -1, NULL, 0);
    if (_video_stream < 0)
    {
        av_log(NULL, AV_LOG_ERROR, "Can't find video stream in input file\n");
        return false;
    }

    _origin_par = _fmt_ctx->streams[_video_stream]->codecpar;
    _codec = avcodec_find_decoder(_origin_par->codec_id);
    if (!_codec)
    {
        av_log(NULL, AV_LOG_ERROR, "Can't find decoder\n");
        return false;
    }

    _ctx = avcodec_alloc_context3(_codec);
    if (!_ctx)
    {
        av_log(NULL, AV_LOG_ERROR, "Can't allocate decoder context\n");
        return false;
    }

    result = avcodec_parameters_to_context(_ctx, _origin_par);
    if (result)
    {
        av_log(NULL, AV_LOG_ERROR, "Can't copy decoder context\n");
        return false;
    }

    result = avcodec_open2(_ctx, _codec, NULL);
    if (result < 0)
    {
        av_log(_ctx, AV_LOG_ERROR, "Can't open decoder\n");
        return false;
    }

    _fr = av_frame_alloc();
    if (!_fr)
    {
        av_log(NULL, AV_LOG_ERROR, "Can't allocate frame\n");
        return false;
    }

    _frBGR = av_frame_alloc();
    if (!_frBGR)
    {
        av_log(NULL, AV_LOG_ERROR, "Can't allocate frame\n");
        return false;
    }

    _size = av_image_get_buffer_size(AV_PIX_FMT_BGR24, _ctx->width, _ctx->height,1);
    _out_buffer = (uint8_t *)av_malloc(_size);
    av_image_fill_arrays(_frBGR->data, _frBGR->linesize, _out_buffer, AV_PIX_FMT_BGR24, _ctx->width, _ctx->height,1);
    _img_convert_ctx = sws_getContext(_ctx->width, _ctx->height, _ctx->pix_fmt, _ctx->width, _ctx->height, AV_PIX_FMT_BGR24, SWS_BICUBIC, NULL, NULL, NULL);

    _pkt = av_packet_alloc();
    if (!_pkt)
    {
        av_log(NULL, AV_LOG_ERROR, "Cannot allocate packet\n");
        return false;
    }
    return true;
}

bool myVideoCapture::read(cv::Mat &image)
{
    if (!_isOpened)
    {
        av_log(NULL, AV_LOG_ERROR, "Cannot open file\n");
        return false;
    }

    int i = 0;
    int result = 0;
    while (result >= 0)
    {
        result = av_read_frame(_fmt_ctx, _pkt);
        if (result >= 0 && _pkt->stream_index != _video_stream)
        {
            av_packet_unref(_pkt);
            continue;
        }

        if (result < 0)
            result = avcodec_send_packet(_ctx, NULL);
        else
        {
            if (_pkt->pts == AV_NOPTS_VALUE)
                _pkt->pts = _pkt->dts = i;
            result = avcodec_send_packet(_ctx, _pkt);
        }
        av_packet_unref(_pkt);

        if (result < 0)
        {
            av_log(NULL, AV_LOG_ERROR, "Error submitting a packet for decoding\n");
            return false;
        }

        while (result >= 0)
        {
            result = avcodec_receive_frame(_ctx, _fr);
            if (result == AVERROR_EOF)
            {
                av_log(NULL, AV_LOG_ERROR, "End of file\n");
                return false;
            }
            if (result == AVERROR(EAGAIN))
            {
                result = 0;
                break;
            }
            if (result < 0)
            {
                av_log(NULL, AV_LOG_ERROR, "Error decoding frame\n");
                return false;
            }

            sws_scale(_img_convert_ctx, (const uint8_t *const *)_fr->data, _fr->linesize, 0, _ctx->height, _frBGR->data, _frBGR->linesize); //YUV to RGB
            cv::Mat(_ctx->height, _ctx->width, CV_8UC3, _out_buffer).copyTo(image);
            av_frame_unref(_fr);
            return true;
        }
        i++;
    }
    return true;
}

myVideoCapture &myVideoCapture::operator>>(cv::Mat &image)
{
    if (!read(image))
        image = cv::Mat();
    return *this;
}

void myVideoCapture::release()
{
    av_packet_free(&_pkt);
    av_frame_free(&_fr);
    av_frame_free(&_frBGR);
    avformat_close_input(&_fmt_ctx);
    avcodec_free_context(&_ctx);
    av_freep(&_out_buffer);
}

int test_myVideoCapture()
{
    myVideoCapture cap("rtsp://10.10.13.174:8554/v");
    // myVideoCapture cap("/home/janessa/Janessa/5.Senary/testFile/video_rgb.mp4");

    if (!cap.isOpened())
    {
        std::cout << "Open capture failed"<<std::endl;
        return 0;
    }

    // int count = 8000;
	cv::Mat last_frame;
    while (1)
    {
        cv::Mat frame;
        cap >> frame;
        if (frame.empty())
            frame=last_frame.clone();
        std::cout << frame.cols << "  " << frame.rows << std::endl;

		cv::imshow("video",frame);
		last_frame=frame.clone();
		cv::waitKey(1);
    }
    return true;
}

int main()
{
    test_myVideoCapture();
}
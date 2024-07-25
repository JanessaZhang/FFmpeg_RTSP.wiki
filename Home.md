Welcome to the FFmpeg_RTSP wiki!

modify it to：
    _size = av_image_get_buffer_size(AV_PIX_FMT_BGR24, _ctx->width, _ctx->height,1);
    _out_buffer = (uint8_t *)av_malloc(_size);
    av_image_fill_arrays(_frBGR->data, _frBGR->linesize, _out_buffer, AV_PIX_FMT_BGR24, _ctx->width, _ctx->height,1);
